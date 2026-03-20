---
name: integration-test-testcontainers
description: >-
  Create integration tests using testcontainers-go for Go projects. Use when
  implementing or modifying code that involves I/O: new HTTP endpoints, repository
  methods, queue consumers, bug fixes touching the database or external services,
  or any change that interacts with MongoDB, Redis, DynamoDB, or SQS. Triggers on
  new handlers, new repositories, data-layer refactors, or any feature that
  persists, reads, or queues data.
---

# Integration Tests with Testcontainers

Write integration tests that exercise real infrastructure (MongoDB, Redis, DynamoDB)
via testcontainers-go, complementing existing unit/mock tests.

## When to Write Integration Tests

- New repository method or new collection/table
- New HTTP handler that persists or reads data
- Bug fix where the root cause is a query, index, or data-shape issue
- Queue producer/consumer changes
- Any code path where mocking hides real failure modes (timeouts, indexes, atomicity)

## Workflow

1. **Identify the I/O boundary** — which repository, cache, or queue is touched?
2. **Pick the container** — read the matching reference:
   - MongoDB → [references/mongodb.md](references/mongodb.md)
   - Redis → [references/redis.md](references/redis.md)
   - DynamoDB → [references/dynamodb.md](references/dynamodb.md)
3. **Write the test** following the rules below.
4. **Run with Docker** — `go test ./path/to/pkg/...` (Docker must be running).
5. **Verify** — confirm the test passes and inspect container logs if it fails.

## Test Rules

### Follow project conventions

Detect the project's assertion style before writing tests:

- **testify** (`assert`/`require`/`mock`) — use when `go.mod` lists `github.com/stretchr/testify`.
- **stdlib** (`testing` + manual checks) — use when the project does not import testify in tests.

### Table-driven structure

Always use the table-driven pattern from `AGENTS.md`:

```go
func TestRepo_Method(t *testing.T) {
    repo, cleanup := setupTestDB(t)
    defer cleanup()

    tests := []struct {
        name        string
        seed        func(t *testing.T)  // insert preconditions
        act         func(t *testing.T)  // call under test
        assert      func(t *testing.T)  // verify outcomes
        expectedErr error
    }{ /* cases */ }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // Arrange
            if tt.seed != nil { tt.seed(t) }
            // Act
            tt.act(t)
            // Assert
            tt.assert(t)
        })
    }
}
```

### Docker availability guard

Every integration test file must skip gracefully when Docker is unavailable:

```go
func isDockerAvailable() bool {
    ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
    defer cancel()
    cmd := exec.CommandContext(ctx, "docker", "info")
    return cmd.Run() == nil
}
```

Call `t.Skip` at the top of each setup helper when Docker is not available.
Also support `go test -short` by checking `testing.Short()`:

```go
if testing.Short() {
    t.Skip("skipping integration test in short mode")
}
```

### Container environment

Set these env vars before creating any container to avoid CI/local auth issues:

```go
os.Setenv("TESTCONTAINERS_RYUK_DISABLED", "true")
os.Setenv("DOCKER_AUTH_CONFIG", "{}")
```

### Cleanup

Return a `cleanup func()` that:

1. Drops the test database / flushes keys / deletes the table.
2. Disconnects the client.
3. Terminates the container.

Use `defer cleanup()` in each test.

### Naming

- Helper file: `testcontainer_helper_test.go` (one per package that needs it).
- Test database: `test_<feature>_<timestamp>` to avoid collisions in parallel runs.
- Test file: `<thing>_integration_test.go` or co-locate in existing `*_test.go`.

### Index / schema parity

Replicate production indexes and constraints inside the helper so tests catch
query-plan and uniqueness issues. Call `EnsureIndexes` or equivalent if the
repository exposes it.

## Adding testcontainers-go to a project

If `go.mod` does not yet list `testcontainers-go`:

```bash
go get github.com/testcontainers/testcontainers-go
go get github.com/testcontainers/testcontainers-go/modules/mongodb   # as needed
go get github.com/testcontainers/testcontainers-go/modules/redis
```

Only add the modules you actually need.
