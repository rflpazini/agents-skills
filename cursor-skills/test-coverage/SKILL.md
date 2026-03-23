---
name: test-coverage
description: >-
  Enforce minimum 80% test coverage on every code change. Use after completing TDD cycles,
  before marking work as done, or when the always-works rule chain runs. Runs JaCoCo for Java
  (Gradle) and `go test -coverprofile` for Go, parses reports, and blocks completion if
  coverage on changed files drops below 80%. Trigger on: after tests pass, before PRs,
  before claiming work is complete.
---

# Test Coverage Gate — 80% Minimum

Every code change must prove ≥80% line coverage on the files it touches. No exceptions.

## Workflow

### 1. Run Tests with Coverage

Detect language, then generate the report:

**Java (Gradle + JaCoCo):**

```bash
./gradlew test jacocoTestReport
```

Report location: `build/reports/jacoco/test/jacocoTestReport.xml`

If submodules exist, also check: `<module>/build/reports/jacoco/test/jacocoTestReport.xml`

**Go:**

```bash
go test -coverprofile=coverage.out -race ./...
go tool cover -func=coverage.out
```

### 2. Identify Changed Files

```bash
git diff --name-only HEAD~1 -- '*.java' '*.go'
```

If working on uncommitted changes:

```bash
git diff --name-only --cached -- '*.java' '*.go'
git diff --name-only -- '*.java' '*.go'
```

Coverage is measured **only on changed production files** — not the entire codebase.

Exclude from coverage measurement:
- Test files (`*Test.java`, `*_test.go`)
- DTOs, enums, configs, and exception classes (match project's Sonar exclusion patterns)
- Generated code (`*Generated.java`, `*_.go`)

### 3. Extract Coverage for Changed Files

**Java** — read [references/jacoco-parsing.md](references/jacoco-parsing.md) for XML parsing details.

For each changed `.java` file, find its `<sourcefile>` entry in the JaCoCo XML report and compute:

```
line_coverage = COVERED / (COVERED + MISSED)
```

from the `<counter type="LINE">` element.

**Go** — parse `coverage.out`:

```bash
go tool cover -func=coverage.out | grep <changed-file>
```

### 4. Enforce the Gate

For each changed production file:
- **≥80%** → PASS
- **<80%** → FAIL — list the file, its current coverage %, and the uncovered line ranges

If ANY changed file fails, stop and fix before proceeding.

### 5. Fix Coverage Gaps

When a file is below 80%, identify the uncovered lines and write tests for them. Prioritize:

1. **Untested branches** — `if/else`, `switch`, `catch` blocks without coverage
2. **Error paths** — exception handlers, null checks, validation failures
3. **Edge cases** — boundary values, empty inputs, concurrent access

Follow the `tdd-java-go` skill for writing new tests (red-green-refactor).

After adding tests, re-run from step 1 until all changed files pass.

### 6. Report

Print a summary table:

```
File                                    Coverage   Status
─────────────────────────────────────────────────────────
PlutoBiSyncService.java                    84.2%   PASS
UserConnectionService.java                 91.0%   PASS
RegistrationFacade.java                    76.3%   FAIL ← needs 3.7% more
```

## What Counts as Production Code

| Include | Exclude |
|---------|---------|
| Services, controllers, handlers | Test classes |
| Domain logic, mappers | DTOs with only getters/setters |
| Repositories (custom query methods) | Config classes (beans only) |
| Kafka consumers/producers | Exception class declarations |
| Utility classes with logic | Generated code |

## Red Flags

- Padding coverage with meaningless assertions (testing getters/setters)
- Writing tests that don't assert behavior — just call methods for coverage
- Excluding files from measurement to game the number
- Lowering the threshold "just this once"

## Completion Checklist

- [ ] `./gradlew test jacocoTestReport` (or `go test -coverprofile`) ran successfully
- [ ] Every changed production file has ≥80% line coverage
- [ ] No coverage padding — every test asserts meaningful behavior
- [ ] Coverage summary table printed and verified
