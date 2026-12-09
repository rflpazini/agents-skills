# AI Agent Skills, Rules & Agents

Reusable skills, rules, and agents for AI coding assistants. Works with any tool that supports the skill/rule format -- Cursor, Claude Code, Codex, and others.

## What are Skills?

Skills are structured instructions that teach AI agents **how** to perform specific tasks. Each skill lives in its own folder with a `SKILL.md` entry point and optional reference material. They're portable across any agent that reads markdown-based skill definitions.

## What are Rules?

Rules are always-on directives that shape agent behavior -- coding standards, workflow constraints, tool preferences. They apply automatically to every interaction. Cursor rules are `.mdc` files in a project's `.cursor/rules/`. Claude Code rules are `.md` files in `~/.claude/rules/` (every project) or a project's `.claude/rules/`; a rule without `paths` frontmatter loads in every session.

## What are Agents?

Agents (Claude Code subagents) are specialized assistants with their own model, tools, and memory. They orchestrate one or more skills to handle complex domains end-to-end. The skill content is portable to any platform; the agent file is the Claude Code wrapper that dispatches to it.

## Skills

| Skill | Description |
|-------|-------------|
| `advisor` | Senior reviewer for decisions, plans, and drafts (pt-BR). Finds the deciding constraint and the blind spots instead of validating. |
| `always-works` | Validation chain: build, run, observe, verify. No "should work" -- only "does work". |
| `article-writing` | Long-form content with consistent voice, structure, and credibility. Includes LinkedIn and dev.to voice patterns. |
| `content-engine` | Multi-platform content creation for social, newsletters, and repurposed campaigns. |
| `excalidraw-diagrams` | Architecture, sequence, ER, state, and flow diagrams through an Excalidraw export MCP tool. |
| `frontend-slides` | HTML presentations with animations, built from scratch or converted from PPTX. |
| `github-profile-readme` | GitHub profile READMEs, repository READMEs, and repo metadata following current best practices. |
| `integration-test-testcontainers` | Integration tests with Testcontainers for Go (Redis, DynamoDB, MongoDB). |
| `market-research` | Market sizing, competitive analysis, and decision-oriented research. |
| `mcp-docker-jira-confluence` | Jira and Confluence access via MCP Docker server. |
| `open-pr` | Create PRs with `[TICKET_KEY]: summary` title, follows repo PR templates. |
| `tdd-java-go` | Red-green-refactor TDD for Java (JUnit 5, Spring Boot) and Go (stdlib, testify). |
| `test-coverage` | Enforce ≥80% line coverage on changed files via JaCoCo / go test -coverprofile. |
| `staff-career-consultant` | Career consultant for Senior→Staff transition based on *The Staff Engineer's Path* and *The Pragmatic Programmer*. |
| `unifi-core` | Entry point and orchestrator for any UniFi/Ubiquiti problem. Owns topology discovery, A/B/C/D/E output contract, anti-pattern catalog. |
| `unifi-diagnose` | Read-only data collection and interpretation for UniFi. Routes to domain skills. |
| `unifi-firewall` | UniFi firewall, NAT, hardware offloading, IDS/IPS. Owns the asymmetric-throughput playbook. |
| `unifi-routing-switching` | UniFi VLANs, static/PBR routes, STP/RSTP, LAG, port profiles. |
| `unifi-wireless` | UniFi WiFi -- band steering, fast roaming (802.11r/k/v), channel width, RF surveys. |
| `unifi-dns-dhcp` | UniFi DNS/DHCP -- per-VLAN DNS, custom resolvers (Pi-hole/Unbound), split DNS. |
| `unifi-ops-ssh` | Safe SSH execution layer for UniFi changes. Risk gates, rollback capture, Always Works (E) gate. |

### UniFi Specialist System

The `unifi-*` skills + `unifi-specialist` agent form a multi-skill system that diagnoses
and fixes any UniFi Network deployment with safety rails. The flow:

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

### Cursor (`cursor-rules/`)

| Rule | Description |
|------|-------------|
| `always-works.mdc` | Enforces TDD → Coverage Gate → Always Works chain on every change. |
| `jira-confluence-mcp.mdc` | Auto-fetches Jira ticket context via MCP when a ticket key is mentioned. |
| `open-pr.mdc` | Enforces draft PRs, tight scope, no leftover TODOs, and pre-PR quality checks. |

### Claude Code (`claude-rules/`)

| Rule | Description |
|------|-------------|
| `always-works.md` | Same TDD → Coverage Gate → Always Works chain as `always-works.mdc`, as a global Claude Code rule. |

## Claude Code Agents

| Agent | Description |
|-------|-------------|
| `code-reviewer` | Staff-level code reviewer for Java and Go with persistent memory. |
| `unifi-specialist` | Senior UniFi/Ubiquiti network engineer. Orchestrates the unifi-* skills end-to-end with topology discovery, root-cause diagnosis, rollback-before-apply safety, and Always Works verification. |

## Structure

```
agents-skills/
  cursor-skills/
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
    tdd-java-go/
    test-coverage/
    staff-career-consultant/
    unifi-core/
      references/
        failure-modes.md
        output-contract.md
        inventory.example.yaml
    unifi-diagnose/
    unifi-firewall/
    unifi-routing-switching/
    unifi-wireless/
    unifi-dns-dhcp/
    unifi-ops-ssh/
  claude-agents/
    code-reviewer.md
    unifi-specialist.md
  cursor-rules/
    always-works.mdc
    jira-confluence-mcp.mdc
    open-pr.mdc
  claude-rules/
    always-works.md
```

## Installation

The recommended approach is **symlinks**, not copies — that way edits in this repo
propagate to every tool immediately and you get a single source of truth.

### Symlink (recommended)

```bash
REPO=~/path/to/agents-skills

# Cursor
ln -s "$REPO/cursor-skills/<skill-name>" ~/.cursor/skills/<skill-name>

# Claude Code
ln -s "$REPO/cursor-skills/<skill-name>" ~/.claude/skills/<skill-name>
ln -s "$REPO/claude-agents/<agent-name>.md" ~/.claude/agents/<agent-name>.md
ln -s "$REPO/claude-rules/<rule-name>.md" ~/.claude/rules/<rule-name>.md

# Codex
ln -s "$REPO/cursor-skills/<skill-name>" ~/.codex/skills/<skill-name>
```

### Copy (one-shot, breaks on repo updates)

```bash
# Cursor
cp -R cursor-skills/* ~/.cursor/skills/
cp cursor-rules/*.mdc /path/to/project/.cursor/rules/

# Claude Code
cp -R cursor-skills/* ~/.claude/skills/
cp claude-agents/*.md ~/.claude/agents/
cp claude-rules/*.md ~/.claude/rules/

# Codex
cp -R cursor-skills/* ~/.codex/skills/
```

Adjust paths to match your agent's configuration directory. The `SKILL.md` + `references/` format is standard across platforms.

### Cursor agent files

Cursor doesn't read user-defined agent files from `~/.cursor/agents/` (the directory
exists but isn't loaded). Agent files in `claude-agents/` are **Claude Code subagents**.
For Cursor, the corresponding skill (e.g. `unifi-core` for the UniFi Specialist) acts as
the entry point — Cursor's skill loader activates it automatically when relevant terms
appear, and the skill internally orchestrates the workflow without needing a separate
agent definition.
