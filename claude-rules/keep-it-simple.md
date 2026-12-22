# Keep It Simple (KISS)

Applies to every new feature, bug fix and refactor, in every project.

- Build the smallest change that meets the acceptance criteria. Start from the minimal diff.
- Reuse existing code, helpers and patterns before you add new ones.
- Don't add speculative safeguards, abstractions, config flags, extra layers or scope the ticket didn't ask for.
- When you see a risk or a gap, state it in one line, with what fixing it would cost. The user decides whether to harden it. Don't build the fix by default.
- Prefer pass-through over transformation. Code only the decisions the ticket actually makes.

KISS doesn't relax the always-works chain. TDD, the 80% coverage gate and live verification still apply in full. Keep the tests to what proves the change.
