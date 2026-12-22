# AI Agent Skills, Rules & Agents

Reusable skills, rules, and subagents for AI coding agents. One `SKILL.md` format and one set of
agent prompts, used across **Claude Code**, **Grok Build**, **Codex**, and **Cursor**.

- [What's inside](#whats-inside)
- [Harness support](#harness-support)
- [Models and effort](#models-and-effort)
- [Skills](#skills)
- [Rules](#rules)
- [Agents](#agents)
- [Structure](#structure)
- [Installation](#installation)
- [License](#license)

## What's inside

- **Skills** teach an agent *how* to do a specific task. Each one is a folder with a `SKILL.md`
  entry point and optional `references/`, loaded on demand when the task matches its description.
- **Rules** are always-on instructions (coding standards, workflow gates) that load into every
  session.
- **Agents** (subagents) are specialists with their own prompt, tools, and memory. They run in a
  separate context. Some orchestrate skills, others review work on their own.

## Harness support

| Harness | Skills | Agents | Rules |
|---------|--------|--------|-------|
| **Claude Code** | `~/.claude/skills/` | `claude-agents/*.md` in `~/.claude/agents/` | `claude-rules/*.md` in `~/.claude/rules/` |
| **Grok Build** | Reads `~/.claude/skills/` | Reads `~/.claude/agents/` | Reads `~/.claude/rules/` |
| **Codex** | `~/.codex/skills/` | `codex-agents/*.toml` in `~/.codex/agents/` | Not ported (Codex uses `AGENTS.md`) |
| **Cursor** | `~/.cursor/skills/` | `~/.cursor/agents/` or a project's `.cursor/agents/` | `cursor-rules/*.mdc` in a project's `.cursor/rules/` |

Grok Build reads the Claude Code folders through its built-in Claude Code compatibility, so a
Claude Code install covers Grok with no extra files. Run `grok inspect` to see what it picked up.

Codex needs its own agent format (TOML with `developer_instructions`), so each agent that runs
there has a port in `codex-agents/`. Keep the port's prompt in sync with the Markdown version.

## Models and effort

The agents don't hard-code a model unless the work needs one, so they run on whatever model the
session uses (Claude Opus, Grok, or GPT in Codex).

| Agent | Claude Code | Grok Build | Codex |
|-------|-------------|------------|-------|
| `code-reviewer` | No `model:` line, so it runs on the session model; `effort: high` | Session model | No `model` key, so it inherits the session's model and reasoning effort |
| `unifi-specialist` | `model: opus` | Not tested | No port |
| `red-team`, `fact-checker` | No `model:` line, so they run on the session model | Not tested | No port |
| `advisor` | No `model:` line, so it runs on the session model; `effort: high` | Not tested | No port |
| `market-researcher` | No `model:` line, so it runs on the session model | Not tested | No port |
| `coverage-checker` | `model: sonnet`, because it only measures | Not tested | No port |

- **Claude Code:** `model:` takes `opus`, `sonnet`, `haiku`, `fable`, `inherit`, or a full
  model ID. `effort:` takes `low`, `medium`, `high`, `xhigh`, or `max`.
- **Grok Build:** a subagent runs on the parent session's model unless it's pinned, either in
  `~/.grok/config.toml` under `[subagents.models]` or by the agent file's own `model`.
- **Codex:** add `model` or `model_reasoning_effort` to the TOML to pin either one.

**Shared memory.** `code-reviewer` keeps one memory file,
`~/.claude/agent-memory/code-reviewer/MEMORY.md`, across all harnesses. Claude Code loads it
automatically (`memory: user`). In Grok and Codex the agent reads it and appends to it itself.
`memory: user` also gives the agent Write and Edit in Claude Code, so "read-only" is an
instruction in the prompt, not a tool restriction.

## Skills

| Skill | Description |
|-------|-------------|
| `advisor` | Senior reviewer for decisions, plans, and drafts (pt-BR). Finds the deciding constraint and the blind spots instead of validating. |
| `always-works` | Validation chain: build, run, observe, verify. No "should work", only "does work". |
| `article-writing` | Long-form content with consistent voice, structure, and credibility. Includes LinkedIn and dev.to voice patterns. |
| `content-engine` | Multi-platform content creation for social, newsletters, and repurposed campaigns. |
| `excalidraw-diagrams` | Architecture, sequence, ER, state, and flow diagrams through an Excalidraw export MCP tool. |
| `frontend-slides` | HTML presentations with animations, built from scratch or converted from PPTX. |
| `github-profile-readme` | GitHub profile READMEs, repository READMEs, and repo metadata following current best practices. |
| `integration-test-testcontainers` | Integration tests with Testcontainers for Go (Redis, DynamoDB, MongoDB). |
| `market-research` | Market sizing, competitive analysis, and decision-oriented research. |
| `mcp-docker-jira-confluence` | Jira and Confluence access via MCP Docker server. |
| `open-pr` | Create PRs with `[TICKET_KEY]: summary` title, follows repo PR templates. |
| `staff-career-consultant` | Career consultant for the Senior to Staff transition, based on *The Staff Engineer's Path* and *The Pragmatic Programmer*. |
| `tdd-java-go` | Red-green-refactor TDD for Java (JUnit 5, Spring Boot) and Go (stdlib, testify). |
| `test-coverage` | Enforce ≥80% line coverage on changed files via JaCoCo / `go test -coverprofile`. |
| `unifi-core` | Entry point and orchestrator for any UniFi/Ubiquiti problem. Owns topology discovery, the A/B/C/D/E output contract, and the anti-pattern catalog. |
| `unifi-diagnose` | Read-only data collection and interpretation for UniFi. Routes to domain skills. |
| `unifi-firewall` | UniFi firewall, NAT, hardware offloading, IDS/IPS. Owns the asymmetric-throughput playbook. |
| `unifi-routing-switching` | UniFi VLANs, static/PBR routes, STP/RSTP, LAG, port profiles. |
| `unifi-wireless` | UniFi WiFi: band steering, fast roaming (802.11r/k/v), channel width, RF surveys. |
| `unifi-dns-dhcp` | UniFi DNS/DHCP: per-VLAN DNS, custom resolvers (Pi-hole/Unbound), split DNS. |
| `unifi-ops-ssh` | Safe SSH execution layer for UniFi changes. Risk gates, rollback capture, Always Works (E) gate. |

### UniFi Specialist System

The `unifi-*` skills and the `unifi-specialist` agent form a multi-skill system that diagnoses
and fixes any UniFi Network deployment with safety rails:

```
unifi-core (always loaded)
    └── unifi-diagnose (data + hypothesis)
        ├── unifi-firewall      ┐
        ├── unifi-routing-       │  one or more, by domain
        │       switching        │
        ├── unifi-wireless       │
        └── unifi-dns-dhcp      ┘
            └── unifi-ops-ssh (execute + verify + always-works gate)
```

Out of scope for the entire system: UniFi Protect, UniFi Access, UniFi Talk.

## Rules

| Rule | Harness | Description |
|------|---------|-------------|
| `claude-rules/always-works.md` | Claude Code, Grok Build | TDD → Coverage Gate → Always Works chain on every change, as a global rule. Measures coverage with the `coverage-checker` agent. |
| `claude-rules/keep-it-simple.md` | Claude Code, Grok Build | Smallest change that meets the acceptance criteria. Risks get reported, not silently built for. Pairs with `always-works`. |
| `cursor-rules/always-works.mdc` | Cursor | Same chain as a Cursor rule (`alwaysApply: true`). |
| `cursor-rules/jira-confluence-mcp.mdc` | Cursor | Auto-fetches Jira ticket context via MCP when a ticket key is mentioned. |
| `cursor-rules/open-pr.mdc` | Cursor | Enforces draft PRs, tight scope, no leftover TODOs, and pre-PR quality checks. |

A Claude Code rule without `paths` frontmatter loads in every session.

## Agents

| Agent | Files | Description |
|-------|-------|-------------|
| `code-reviewer` | `claude-agents/code-reviewer.md` (Claude Code, Grok Build), `codex-agents/code-reviewer.toml` (Codex) | Staff-level, read-only code reviewer for Java and Go with persistent memory shared across harnesses. |
| `unifi-specialist` | `claude-agents/unifi-specialist.md` | Senior UniFi/Ubiquiti network engineer. Orchestrates the `unifi-*` skills end-to-end with topology discovery, root-cause diagnosis, rollback-before-apply safety, and Always Works verification. |
| `red-team` | `claude-agents/red-team.md` | Attacks a plan or proposal before approval. Ends with PASS, PASS WITH REQUIRED CHANGES or FAIL. |
| `fact-checker` | `claude-agents/fact-checker.md` | Opens the sources behind each claim and marks it VERIFIED, PARTIALLY VERIFIED or UNVERIFIED in an evidence ledger. |
| `advisor` | `claude-agents/advisor.md` | Independent verdict on a plan, decision or text (pt-BR). Runs the `advisor` skill without seeing the conversation behind the plan. |
| `market-researcher` | `claude-agents/market-researcher.md` | Researches one competitor, product or topic and returns a short, sourced summary. Runs the `market-research` skill. |
| `coverage-checker` | `claude-agents/coverage-checker.md` | Runs the coverage gate for the whole branch and returns only the pass/fail table and uncovered lines. Runs the `test-coverage` skill and never writes tests. |

### Agents that run a skill

`advisor`, `market-researcher` and `coverage-checker` are thin wrappers. Each one preloads its skill
through the `skills:` frontmatter field, so the method lives only in the `SKILL.md`. Install the
matching skill along with the agent.

- **Use the agent** for independent work: a second opinion, one research topic per agent in
  parallel, or a test run whose output would fill the main session.
- **Use the skill** for a quick question, or when the work needs back and forth with you.

An agent doesn't see the conversation and can't ask you questions, so put everything it needs in
the prompt. If you get a skill from a plugin, use its full name in the agent file, such as
`market-research:market-research`.

## Structure

```
agents-skills/
  cursor-skills/        # skills (portable, despite the folder name)
    advisor/
    always-works/
    article-writing/
    content-engine/
    excalidraw-diagrams/
    frontend-slides/
    github-profile-readme/
    integration-test-testcontainers/
    market-research/
    mcp-docker-jira-confluence/
    open-pr/
    staff-career-consultant/
    tdd-java-go/
    test-coverage/
    unifi-core/
    unifi-diagnose/
    unifi-dns-dhcp/
    unifi-firewall/
    unifi-ops-ssh/
    unifi-routing-switching/
    unifi-wireless/
  claude-agents/        # Claude Code subagents, also read by Grok Build
    advisor.md
    code-reviewer.md
    coverage-checker.md
    fact-checker.md
    market-researcher.md
    red-team.md
    unifi-specialist.md
  codex-agents/         # Codex ports of the agents
    code-reviewer.toml
  claude-rules/         # Claude Code rules, also read by Grok Build
    always-works.md
    keep-it-simple.md
  cursor-rules/         # Cursor rules
    always-works.mdc
    jira-confluence-mcp.mdc
    open-pr.mdc
  LICENSE
  THIRD_PARTY_NOTICES.md # credits for skills adapted from other projects
```

## Installation

Use **symlinks** so edits in this repo reach every harness at once.

```bash
REPO=~/path/to/agents-skills

# Claude Code (Grok Build picks these up too)
ln -s "$REPO/cursor-skills/<skill-name>"   ~/.claude/skills/<skill-name>
ln -s "$REPO/claude-agents/<agent-name>.md" ~/.claude/agents/<agent-name>.md
ln -s "$REPO/claude-rules/<rule-name>.md"   ~/.claude/rules/<rule-name>.md

# Codex
ln -s "$REPO/cursor-skills/<skill-name>"     ~/.codex/skills/<skill-name>
ln -s "$REPO/codex-agents/<agent-name>.toml" ~/.codex/agents/<agent-name>.toml

# Cursor
ln -s "$REPO/cursor-skills/<skill-name>"   ~/.cursor/skills/<skill-name>
ln -s "$REPO/claude-agents/<agent-name>.md" ~/.cursor/agents/<agent-name>.md
cp "$REPO"/cursor-rules/*.mdc /path/to/project/.cursor/rules/
```

To copy instead (a one-shot install that doesn't follow repo updates), use `cp -R` with the
same source and target paths.

Cursor loads subagent files from version 2.4 on. If your Cursor doesn't load an agent, the
matching skill (for example `unifi-core` for the UniFi Specialist) works as the entry point on
its own.

## License

[MIT](LICENSE). Some skills are adapted from other MIT projects, listed in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
