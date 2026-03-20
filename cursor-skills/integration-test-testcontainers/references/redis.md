# Redis Testcontainer

## Module

```
github.com/testcontainers/testcontainers-go/modules/redis
```

Install:

```bash
go get github.com/testcontainers/testcontainers-go/modules/redis
```

## Setup Helper

```go
package mypackage

import (
	"context"
	"os"
	"os/exec"
	"testing"
	"time"

	"github.com/redis/go-redis/v9"
	tcredis "github.com/testcontainers/testcontainers-go/modules/redis"
)

func isDockerAvailable() bool {
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()
	cmd := exec.CommandContext(ctx, "docker", "info")
	return cmd.Run() == nil
}

func setupRedisContainer(t *testing.T) (*redis.Client, func()) {
	t.Helper()

	if testing.Short() {
		t.Skip("skipping integration test in short mode")
	}
	if !isDockerAvailable() {
		t.Skip("Docker not available, skipping integration test")
	}

	os.Setenv("TESTCONTAINERS_RYUK_DISABLED", "true")
	os.Setenv("DOCKER_AUTH_CONFIG", "{}")

	ctx := context.Background()

	container, err := tcredis.Run(ctx, "redis:7-alpine")
	if err != nil {
		t.Skipf("Failed to start Redis container: %v", err)
		return nil, func() {}
	}

	connStr, err := container.ConnectionString(ctx)
	if err != nil {
		container.Terminate(ctx)
		t.Fatalf("Failed to get connection string: %v", err)
	}

	opts, err := redis.ParseURL(connStr)
	if err != nil {
		container.Terminate(ctx)
		t.Fatalf("Failed to parse Redis URL: %v", err)
	}

	client := redis.NewClient(opts)

	if err := client.Ping(ctx).Err(); err != nil {
		client.Close()
		container.Terminate(ctx)
		t.Fatalf("Failed to ping Redis: %v", err)
	}

	cleanup := func() {
		ctx := context.Background()
		client.FlushAll(ctx)
		client.Close()
		container.Terminate(ctx)
	}

	return client, cleanup
}
```

## Returning a Cache/Service wrapper

```go
func setupTestCache(t *testing.T) (*MyCacheService, func()) {
	t.Helper()

	client, cleanup := setupRedisContainer(t)
	svc := NewMyCacheService(client)

	return svc, cleanup
}
```

## Test Pattern

```go
func TestCache_SetAndGet(t *testing.T) {
	client, cleanup := setupRedisContainer(t)
	if client == nil {
		return
	}
	defer cleanup()

	ctx := context.Background()

	tests := []struct {
		name     string
		key      string
		value    string
		ttl      time.Duration
		wantErr  bool
		wantMiss bool
	}{
		{
			name:  "set and retrieve",
			key:   "user:123",
			value: `{"name":"test"}`,
			ttl:   10 * time.Second,
		},
		{
			name:     "key not found",
			key:      "nonexistent",
			wantMiss: true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			// Arrange
			if tt.value != "" {
				client.Set(ctx, tt.key, tt.value, tt.ttl)
			}

			// Act
			val, err := client.Get(ctx, tt.key).Result()

			// Assert
			if tt.wantMiss {
				// redis.Nil for missing keys
				if err != redis.Nil {
					t.Errorf("expected redis.Nil, got %v", err)
				}
				return
			}
			if err != nil {
				t.Fatalf("Get: %v", err)
			}
			if val != tt.value {
				t.Errorf("got %q, want %q", val, tt.value)
			}
		})
	}
}
```

## Testing Pub/Sub

```go
func TestPubSub(t *testing.T) {
	client, cleanup := setupRedisContainer(t)
	if client == nil {
		return
	}
	defer cleanup()

	ctx := context.Background()
	sub := client.Subscribe(ctx, "events")
	defer sub.Close()

	// Publish after a short delay
	go func() {
		time.Sleep(100 * time.Millisecond)
		client.Publish(ctx, "events", "hello")
	}()

	// Act
	msg, err := sub.ReceiveMessage(ctx)

	// Assert
	if err != nil {
		t.Fatalf("ReceiveMessage: %v", err)
	}
	if msg.Payload != "hello" {
		t.Errorf("payload = %q, want %q", msg.Payload, "hello")
	}
}
```

## Testing Key Expiry (TTL)

```go
func TestKeyExpiry(t *testing.T) {
	client, cleanup := setupRedisContainer(t)
	if client == nil {
		return
	}
	defer cleanup()

	ctx := context.Background()

	client.Set(ctx, "ephemeral", "data", 200*time.Millisecond)
	time.Sleep(300 * time.Millisecond)

	_, err := client.Get(ctx, "ephemeral").Result()
	if err != redis.Nil {
		t.Errorf("expected key to expire, got err=%v", err)
	}
}
```
