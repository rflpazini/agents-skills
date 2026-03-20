# MongoDB Testcontainer

## Module

```
github.com/testcontainers/testcontainers-go/modules/mongodb
```

## Setup Helper

Place in `testcontainer_helper_test.go` within the package that needs it.

### Returning a `*mongo.Collection`

Use when tests operate directly on a collection (processor, searcher tests):

```go
package mypackage

import (
	"context"
	"os"
	"os/exec"
	"testing"
	"time"

	"github.com/testcontainers/testcontainers-go/modules/mongodb"
	"go.mongodb.org/mongo-driver/v2/mongo"
	"go.mongodb.org/mongo-driver/v2/mongo/options"
)

func isDockerAvailable() bool {
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()
	cmd := exec.CommandContext(ctx, "docker", "info")
	return cmd.Run() == nil
}

func setupMongoContainer(t *testing.T, collectionName string) (*mongo.Collection, func()) {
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

	container, err := mongodb.Run(ctx, "mongo:8")
	if err != nil {
		t.Skipf("Failed to start MongoDB container: %v", err)
		return nil, func() {}
	}

	connStr, err := container.ConnectionString(ctx)
	if err != nil {
		container.Terminate(ctx)
		t.Fatalf("Failed to get connection string: %v", err)
	}

	client, err := mongo.Connect(options.Client().ApplyURI(connStr))
	if err != nil {
		container.Terminate(ctx)
		t.Fatalf("Failed to connect: %v", err)
	}

	if err := client.Ping(ctx, nil); err != nil {
		client.Disconnect(ctx)
		container.Terminate(ctx)
		t.Fatalf("Failed to ping: %v", err)
	}

	dbName := "test_" + collectionName + "_" + time.Now().Format("20060102_150405")
	collection := client.Database(dbName).Collection(collectionName)

	cleanup := func() {
		ctx := context.Background()
		client.Database(dbName).Drop(ctx)
		client.Disconnect(ctx)
		container.Terminate(ctx)
	}

	return collection, cleanup
}
```

### Returning a Repository

Use when testing a repository struct that wraps a collection:

```go
func setupTestRepo(t *testing.T) (*MyRepository, func()) {
	t.Helper()

	collection, cleanup := setupMongoContainer(t, "my_items")

	repo := NewMyRepository(collection)

	if err := repo.EnsureIndexes(context.Background()); err != nil {
		cleanup()
		t.Fatalf("Failed to create indexes: %v", err)
	}

	return repo, cleanup
}
```

### Panic-safe container creation

Use in packages where container startup may panic (e.g., Docker socket issues):

```go
var container *mongodb.MongoDBContainer
var startErr error

func() {
	defer func() {
		if r := recover(); r != nil {
			startErr = fmt.Errorf("panic: %v", r)
		}
	}()
	container, startErr = mongodb.Run(ctx, "mongo:8")
}()

if startErr != nil {
	t.Skipf("Container startup failed: %v", startErr)
	return nil, func() {}
}
```

## Index Parity

Always replicate production indexes. If the repository has `EnsureIndexes`, call it.
Otherwise, manually create the same indexes:

```go
indexes := []mongo.IndexModel{
	{
		Keys:    bson.D{{Key: "email", Value: 1}},
		Options: options.Index().SetName("idx_email").SetUnique(true),
	},
}
_, err := collection.Indexes().CreateMany(ctx, indexes)
```

## Test Pattern

```go
func TestMyRepo_Create(t *testing.T) {
	repo, cleanup := setupTestRepo(t)
	if repo == nil {
		return
	}
	defer cleanup()

	ctx := context.Background()

	tests := []struct {
		name        string
		input       *MyEntity
		expectedErr error
	}{
		{
			name:  "valid entity",
			input: &MyEntity{Name: "test", Email: "a@b.com"},
		},
		{
			name:        "duplicate email",
			input:       &MyEntity{Name: "dup", Email: "a@b.com"},
			expectedErr: ErrDuplicateEmail,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			// Act
			err := repo.Create(ctx, tt.input)

			// Assert — adapt to testify or stdlib per project convention
			if tt.expectedErr != nil {
				assert.ErrorIs(t, err, tt.expectedErr)
			} else {
				assert.NoError(t, err)
			}
		})
	}
}
```
