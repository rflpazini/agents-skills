# Go TDD Reference

## Test Framework: stdlib `testing` + testify

### Test Structure

```go
func TestFindByID_ReturnsUser_WhenExists(t *testing.T) {
    repo := &mockRepo{users: map[int64]*User{1: {ID: 1, Email: "alice@test.com"}}}
    svc := NewUserService(repo)

    got, err := svc.FindByID(context.Background(), 1)

    require.NoError(t, err)
    assert.Equal(t, "alice@test.com", got.Email)
}

func TestFindByID_ReturnsError_WhenMissing(t *testing.T) {
    repo := &mockRepo{users: map[int64]*User{}}
    svc := NewUserService(repo)

    _, err := svc.FindByID(context.Background(), 99)

    require.ErrorIs(t, err, ErrNotFound)
}
```

### Naming Convention

`TestMethodName_ExpectedBehavior_Condition`

Good: `TestPublish_SkipsKafka_WhenAnonymousEmail`
Bad: `TestPublish`, `Test1`, `TestPublishWorks`

### Table-Driven Tests

The idiomatic Go pattern for testing multiple cases:

```go
func TestIsValidEmail(t *testing.T) {
    tests := []struct {
        name  string
        email string
        want  bool
    }{
        {"empty string", "", false},
        {"valid email", "user@example.com", true},
        {"missing at sign", "no-at-sign", false},
        {"anonymous email", "guest_x@guest.example", false},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := IsValidEmail(tt.email)
            assert.Equal(t, tt.want, got)
        })
    }
}
```

### Assertions: testify

```go
// require — fails immediately (use for preconditions)
require.NoError(t, err)
require.NotNil(t, result)

// assert — continues on failure (use for actual assertions)
assert.Equal(t, expected, got)
assert.Contains(t, slice, element)
assert.ErrorIs(t, err, ErrNotFound)
assert.ErrorContains(t, err, "not found")
```

Rule: `require` for setup/preconditions, `assert` for the actual verification.

### Mocking: Interfaces

Go doesn't need a mocking framework for most cases. Define small interfaces, implement test doubles:

```go
type UserRepository interface {
    FindByID(ctx context.Context, id int64) (*User, error)
}

type mockRepo struct {
    users map[int64]*User
}

func (m *mockRepo) FindByID(_ context.Context, id int64) (*User, error) {
    u, ok := m.users[id]
    if !ok {
        return nil, ErrNotFound
    }
    return u, nil
}
```

Use mockgen/gomock only when the interface is large and manually implementing is impractical.

### Benchmarks

```go
func BenchmarkProcessMessage(b *testing.B) {
    svc := setupService()
    msg := createTestMessage()

    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _ = svc.ProcessMessage(context.Background(), msg)
    }
}
```

Run: `go test -bench=BenchmarkProcessMessage -benchmem ./...`

### Run Commands

```bash
# Single test
go test -run TestFindByID_ReturnsUser ./pkg/user/

# All tests in package
go test ./pkg/user/

# All tests with race detector
go test -race ./...

# Verbose with coverage
go test -v -cover ./...

# Benchmark
go test -bench=. -benchmem ./pkg/user/
```

### Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Large interfaces | Keep interfaces small (1-3 methods). Accept interfaces, return structs. |
| Global state in tests | Pass dependencies explicitly. Use `t.Cleanup` for teardown. |
| Ignoring `-race` | Always run with `-race` in CI. Data races are silent bugs. |
| Not using `t.Helper()` | Mark helper functions with `t.Helper()` for accurate line numbers. |
| `time.Sleep` in tests | Use channels, `sync.WaitGroup`, or `require.Eventually`. |
| Exporting test helpers | Keep test helpers in `_test.go` files. |
