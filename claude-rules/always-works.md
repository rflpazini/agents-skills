# Always Works

Source: https://github.com/rflpazini/agents-skills/blob/main/cursor-rules/always-works.mdc (Cursor `alwaysApply: true`; a Claude Code rule with no `paths` frontmatter loads in every session).

Every code change (features, bug fixes, refactors, config changes) follows this chain:

## 1. TDD — Write tests first

Invoke the `tdd-java-go` skill and follow red-green-refactor strictly:
- **RED**: Write a failing test before any production code
- **GREEN**: Write minimal code to pass
- **REFACTOR**: Clean up with tests green — apply SOLID, eliminate dead code, use Java 17 / Go idioms

No production code without a failing test first.

## 2. Coverage Gate — Prove it's tested

After TDD is complete, run the `coverage-checker` agent with the repository path and base branch. It measures with `./gradlew test jacocoTestReport` (or `go test -coverprofile` for Go). If the agent isn't available, invoke the `test-coverage` skill instead. Enforce:
- Every changed production file has **≥80% line coverage**
- Print the coverage summary table
- If any file is below 80%, write more tests in the main session, then run the agent again before proceeding

No PR without meeting the coverage gate.

## 3. Always Works — Prove it works

After coverage is verified, invoke the `always-works` skill and verify:
- Built and ran the code successfully
- Triggered the exact feature modified
- Personally observed the expected result
- Checked logs/output for hidden failures
- All tests pass with clean output

"Should work" is never acceptable — only "does work" backed by evidence.
