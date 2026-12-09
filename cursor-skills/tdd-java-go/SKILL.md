---
name: tdd-java-go
description: >-
  Test-driven development for Java and Go projects. Use when implementing any feature, bug fix,
  refactor, or behavior change in Java (JUnit 5, Spring Boot, Gradle) or Go (stdlib testing, testify).
  Enforces red-green-refactor with a refactoring philosophy that prioritizes performance, readability,
  simplicity, and zero tolerance for over-engineering. Trigger on: new features, bug fixes, adding tests,
  refactoring code, or any task that modifies production logic.
---

# TDD for Java & Go

Write the test first. Watch it fail. Write minimal code to pass. Refactor ruthlessly.

## The rule

No production code without a failing test first. If you wrote production code before its test in this task, set it aside and rebuild it from a failing test instead of adapting it. Existing code you are fixing or refactoring is fine to change once a test covers the behavior.

## Red-Green-Refactor

### RED — Write One Failing Test

One test. One behavior. Clear name.

**Detect language, then read the reference:**
- **Java**: Read [references/java-tdd.md](references/java-tdd.md) for JUnit 5, Mockito, AssertJ patterns
- **Go**: Read [references/go-tdd.md](references/go-tdd.md) for table-driven tests, testify, benchmark patterns

Requirements:
- Test name describes the behavior: `whatHappens_whenCondition`
- One assertion per test (compound assertions on the same object are fine)
- Real objects over mocks. Mock only external boundaries (DB, Kafka, HTTP)
- No implementation details in the test — test behavior, not internals

### Verify RED — Watch It Fail

Run it before writing production code: a test you never saw fail may not be testing anything.

```bash
# Java
./gradlew test --tests "*.ClassTest.methodName"

# Go
go test -run TestMethodName ./pkg/...
```

Confirm:
- Test **fails** (not errors from compilation/syntax)
- Failure message matches expected missing behavior
- If test passes immediately → you're testing existing behavior. Fix the test.

### GREEN — Minimal Code to Pass

Write the simplest, most obvious code that makes the test green. Nothing more.

- No features the test doesn't require
- No abstractions the test doesn't force
- No optimization until it matters
- Ugly is fine. It's about to be refactored.

### Verify GREEN — Watch It Pass

```bash
# Java — run full suite to catch regressions
./gradlew test

# Go — with race detector
go test -race ./...
```

Confirm:
- New test passes
- All existing tests still pass
- Output clean — no warnings, no swallowed errors

Test fails? Fix the code, never the test.
Other tests broke? Fix now, before moving on.

### REFACTOR — Make It Right

This is where the code becomes production-grade. Read [references/refactor-standards.md](references/refactor-standards.md) for the full refactoring philosophy.

Core principles during refactor:
1. **Readability first** — Can someone understand the intent in 10 seconds?
2. **Flatten control flow** — Early returns over nested conditionals
3. **Delete, don't add** — Remove dead code, unused abstractions, speculative generality
4. **Performance where it matters** — Pre-allocate, batch, avoid N+1. Measure, don't guess.
5. **No over-engineering** — One implementation? No interface. One caller? No abstraction.

Keep all tests green. Don't add behavior. Refactor only.

### Repeat

Next failing test for the next behavior. One cycle at a time.

## Workflow Summary

```
1. Write one failing test
2. Run it → confirm it fails correctly
3. Write minimal code to pass
4. Run all tests → confirm all green
5. Refactor → keep all tests green
6. Repeat from 1
```

## When to Mock vs When to Use Real Objects

| Mock | Real |
|------|------|
| Database repositories | Value objects, DTOs, POJOs |
| Kafka publishers/consumers | Domain logic, mappers |
| HTTP clients, external APIs | Configuration, builders |
| Time/Clock (inject `Clock`) | Collections, streams |

If you're mocking more than 3 things in a test, the design is too coupled. Refactor the production code.

## Edge Cases to Always Cover

- Null/nil inputs
- Empty strings and collections
- Boundary values (0, -1, MAX_INT)
- Concurrent access (use `-race` in Go, verify thread safety in Java)
- Error paths — every `catch`/`if err != nil` branch needs a test

## Red Flags — Stop and Start Over

- Wrote production code before a test
- Test passes on first run
- Can't explain why the test failed
- Mocking the class under test
- Test name is `test1` or `testIt` or `shouldWork`
- Rationalizing "just this once" or "I'll add tests later"
- Keeping pre-TDD code as "reference"

## Completion Checklist

- [ ] Every new function/method has a failing test that preceded it
- [ ] Watched each test fail before implementing
- [ ] All tests pass (including pre-existing)
- [ ] Refactored with tests green — no dead code, no unnecessary abstractions
- [ ] Edge cases and error paths covered
- [ ] Output clean — no warnings, no deprecations, no swallowed exceptions
