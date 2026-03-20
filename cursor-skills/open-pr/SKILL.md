---
name: open-pr
description: >-
  Create pull requests with consistent formatting. Use when the user asks to
  open a PR, create a PR, submit a PR, or push and create a pull request.
  Enforces title convention [TICKET_KEY]: summary, follows the repo's
  pull_request_template.md if present, and writes a concise bullet-point
  description of what changed and why.
---

# Open PR

## Title Format

```
[TICKET_KEY]: Short imperative summary
```

Examples:
- `[STCBE-1077]: Introduce UserAccountUpdateNotifier`
- `[STCBE-842]: Fix race condition in session refresh`
- `[PCAD-310]: Remove deprecated PlutoSync v1 endpoints`

Extract the ticket key from the branch name (e.g. `feature/STCBE-1077-notifier` → `STCBE-1077`).
If the branch has no ticket key, ask the user.

## Body

1. **Check for a PR template**: look for `.github/pull_request_template.md` or `PULL_REQUEST_TEMPLATE.md` in the repo root. If found, follow its structure.
2. **Write a brief summary** at the top — short bullet points describing what changed. Focus on the *what* and *why*, skip the *how*. One bullet per logical change, 1-2 lines each.
3. **Fill checklists** from the template honestly. Check items that apply, leave unchecked items with a short reason if needed.

Example summary:

```markdown
- Add `UserAccountUpdateNotifier` interface to decouple service layer from transport details
- Centralize account-update Kafka publishing through `UserAccountService.updateUserAccount()`
- Remove direct `PlutoUserRegistrationKafkaPublisher` dependency from 4 call-sites
- Resolves cyclic dependency flagged by Sonar
```

## Workflow

1. Run `git status` and `git log` to understand what's being shipped
2. If a Jira ticket key is available, fetch the ticket via MCP for extra context
3. Compose title and body following the rules above
4. Push the branch with `git push -u origin HEAD`
5. Create the PR as draft with `gh pr create --draft --title "..." --body "..."`
6. Return the PR URL to the user
