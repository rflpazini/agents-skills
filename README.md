# Cursor Skills & Rules Backup

Personal backup of custom Cursor AI skills and workspace rules.

## Structure

```
cursor-skills/          # ~/.cursor/skills/
  always-works/         # Always Works validation skill
  article-writing/      # Long-form content writing
  content-engine/       # Multi-platform content creation
  frontend-slides/      # HTML presentation builder
  market-research/      # Market & competitive analysis
  mcp-docker-jira-confluence/  # Jira & Confluence via MCP
  tdd-java-go/          # TDD for Java & Go projects

cursor-rules/           # Workspace-level .cursor/rules/
  always-works.mdc      # TDD + verification chain
  jira-confluence-mcp.mdc  # Jira/Confluence MCP integration rule
```

## Restoring

**Skills** — copy into `~/.cursor/skills/`:

```bash
cp -R cursor-skills/* ~/.cursor/skills/
```

**Rules** — copy into your project's `.cursor/rules/`:

```bash
cp cursor-rules/*.mdc /path/to/your/project/.cursor/rules/
```
