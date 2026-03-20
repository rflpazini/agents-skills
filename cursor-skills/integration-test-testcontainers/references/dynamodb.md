# DynamoDB Local Testcontainer

DynamoDB Local runs as a generic container (no official testcontainers module).
Use `testcontainers-go` core with the `amazon/dynamodb-local` image.

## Module

```
github.com/testcontainers/testcontainers-go  (core, no extra module)
```

## Setup Helper

```go
package mypackage

import (
	"context"
	"fmt"
	"os"
	"os/exec"
	"testing"
	"time"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/credentials"
	"github.com/aws/aws-sdk-go-v2/service/dynamodb"
	"github.com/testcontainers/testcontainers-go"
	"github.com/testcontainers/testcontainers-go/wait"
)

func isDockerAvailable() bool {
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()
	cmd := exec.CommandContext(ctx, "docker", "info")
	return cmd.Run() == nil
}

func setupDynamoDBContainer(t *testing.T) (*dynamodb.Client, func()) {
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

	req := testcontainers.ContainerRequest{
		Image:        "amazon/dynamodb-local:latest",
		ExposedPorts: []string{"8000/tcp"},
		WaitingFor:   wait.ForListeningPort("8000/tcp").WithStartupTimeout(30 * time.Second),
	}

	container, err := testcontainers.GenericContainer(ctx, testcontainers.GenericContainerRequest{
		ContainerRequest: req,
		Started:          true,
	})
	if err != nil {
		t.Skipf("Failed to start DynamoDB container: %v", err)
		return nil, func() {}
	}

	host, err := container.Host(ctx)
	if err != nil {
		container.Terminate(ctx)
		t.Fatalf("Failed to get host: %v", err)
	}

	port, err := container.MappedPort(ctx, "8000")
	if err != nil {
		container.Terminate(ctx)
		t.Fatalf("Failed to get port: %v", err)
	}

	endpoint := fmt.Sprintf("http://%s:%s", host, port.Port())

	cfg, err := config.LoadDefaultConfig(ctx,
		config.WithRegion("us-east-1"),
		config.WithCredentialsProvider(credentials.NewStaticCredentialsProvider("dummy", "dummy", "dummy")),
	)
	if err != nil {
		container.Terminate(ctx)
		t.Fatalf("Failed to load AWS config: %v", err)
	}

	client := dynamodb.NewFromConfig(cfg, func(o *dynamodb.Options) {
		o.BaseEndpoint = aws.String(endpoint)
	})

	cleanup := func() {
		container.Terminate(context.Background())
	}

	return client, cleanup
}
```

## Table Creation

Create tables matching production schema before running tests:

```go
func createTestTable(t *testing.T, client *dynamodb.Client, tableName string) {
	t.Helper()

	ctx := context.Background()

	_, err := client.CreateTable(ctx, &dynamodb.CreateTableInput{
		TableName: aws.String(tableName),
		KeySchema: []types.KeySchemaElement{
			{AttributeName: aws.String("PK"), KeyType: types.KeyTypeHash},
			{AttributeName: aws.String("SK"), KeyType: types.KeyTypeRange},
		},
		AttributeDefinitions: []types.AttributeDefinition{
			{AttributeName: aws.String("PK"), AttributeType: types.ScalarAttributeTypeS},
			{AttributeName: aws.String("SK"), AttributeType: types.ScalarAttributeTypeS},
		},
		BillingMode: types.BillingModePayPerRequest,
	})
	if err != nil {
		t.Fatalf("Failed to create table %s: %v", tableName, err)
	}

	waiter := dynamodb.NewTableExistsWaiter(client)
	if err := waiter.Wait(ctx, &dynamodb.DescribeTableInput{
		TableName: aws.String(tableName),
	}, 30*time.Second); err != nil {
		t.Fatalf("Table %s not ready: %v", tableName, err)
	}
}
```

## Returning a Repository wrapper

```go
func setupTestThrottle(t *testing.T) (*InstanceThrottleRepo, func()) {
	t.Helper()

	client, cleanup := setupDynamoDBContainer(t)
	tableName := "test_throttle_" + time.Now().Format("150405")
	createTestTable(t, client, tableName)

	repo := NewInstanceThrottleRepo(client, tableName)
	return repo, cleanup
}
```

## Test Pattern

```go
func TestThrottle_Acquire(t *testing.T) {
	repo, cleanup := setupTestThrottle(t)
	if repo == nil {
		return
	}
	defer cleanup()

	ctx := context.Background()

	tests := []struct {
		name     string
		instance string
		delay    time.Duration
		wantWait bool
	}{
		{
			name:     "first acquire no wait",
			instance: "inst-1",
			delay:    time.Second,
		},
		{
			name:     "second acquire waits",
			instance: "inst-1",
			delay:    time.Second,
			wantWait: true,
		},
		{
			name:     "different instance no wait",
			instance: "inst-2",
			delay:    time.Second,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			// Act
			waited, err := repo.Acquire(ctx, tt.instance, tt.delay)

			// Assert
			if err != nil {
				t.Fatalf("Acquire: %v", err)
			}
			if tt.wantWait && waited == 0 {
				t.Error("expected non-zero wait")
			}
			if !tt.wantWait && waited > 0 {
				t.Errorf("unexpected wait: %v", waited)
			}
		})
	}
}
```

## Notes

- DynamoDB Local uses dummy credentials — never use real AWS keys.
- Table creation is fast locally but add the waiter to be safe.
- GSIs and LSIs can be added to `CreateTableInput` to match production schemas.
- For TTL tests, DynamoDB Local does **not** honor TTL expiration automatically;
  test the write path only, not time-based deletion.
