# AI Agent Skills & Rules

Reusable skills and rules for AI coding agents. Works with any tool that supports the skill/rule format -- Cursor, Claude Code, Codex, and others.

## What are Skills?

Skills are structured instructions that teach AI agents **how** to perform specific tasks. Each skill lives in its own folder with a `SKILL.md` entry point and optional reference material. They're portable across any agent that reads markdown-based skill definitions.

## What are Rules?

Rules (`.mdc` files) are always-on directives that shape agent behavior at the workspace level -- coding standards, workflow constraints, tool preferences. They apply automatically to every interaction within a project.

## Skills

| Skill | Description |
|-------|-------------|
| `always-works` | Validation chain: build, run, observe, verify. No "should work" -- only "does work". |
| `article-writing` | Long-form content with consistent voice, structure, and credibility. |
| `content-engine` | Multi-platform content creation for social, newsletters, and repurposed campaigns. |
| `frontend-slides` | HTML presentations with animations, built from scratch or converted from PPTX. |
| `integration-test-testcontainers` | Integration tests with Testcontainers for Go (Redis, DynamoDB, MongoDB). |
| `market-research` | Market sizing, competitive analysis, and decision-oriented research. |
| `mcp-docker-jira-confluence` | Jira and Confluence access via MCP Docker server. |
| `open-pr` | Create PRs with `[TICKET_KEY]: summary` title, follows repo PR templates. |
| `tdd-java-go` | Red-green-refactor TDD for Java (JUnit 5, Spring Boot) and Go (stdlib, testify). |
| `test-coverage` | Enforce ≥80% line coverage on changed files via JaCoCo / go test -coverprofile. |
| `staff-career-consultant` | Career consultant for Senior→Staff transition based on *The Staff Engineer's Path* and *The Pragmatic Programmer*. |

## Rules

| Rule | Description |
|------|-------------|
| `always-works.mdc` | Enforces TDD → Coverage Gate → Always Works chain on every change. |
| `jira-confluence-mcp.mdc` | Auto-fetches Jira ticket context via MCP when a ticket key is mentioned. |
| `open-pr.mdc` | Enforces draft PRs, tight scope, no leftover TODOs, and pre-PR quality checks. |

## Structure

```
skills/
  cursor-skills/
    always-works/
    article-writing/
    content-engine/
    frontend-slides/
    integration-test-testcontainers/
    market-research/
    mcp-docker-jira-confluence/
    open-pr/
    tdd-java-go/
    test-coverage/
    staff-career-consultant/
  claude-agents/
    code-reviewer.md
  cursor-rules/
    always-works.mdc
    jira-confluence-mcp.mdc
    open-pr.mdc
```

## Claude Code Agents

| Agent | Description |
|-------|-------------|
| `code-reviewer` | Staff-level code reviewer for Java and Go with persistent memory. |

## Installation

### Cursor

```bash
cp -R cursor-skills/* ~/.cursor/skills/
cp cursor-rules/*.mdc /path/to/project/.cursor/rules/
```

### Claude Code

```bash
cp -R cursor-skills/* ~/.claude/skills/
cp claude-agents/*.md ~/.claude/agents/
```

### Codex

```bash
cp -R cursor-skills/* ~/.codex/skills/
```

Adjust paths to match your agent's configuration directory. The skill format (`SKILL.md` + `references/`) is standard across platforms.
