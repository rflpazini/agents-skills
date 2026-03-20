---
name: mcp-docker-jira-confluence
description: Access Jira and Confluence via the MCP_DOCKER server. Use when the user mentions Jira ticket keys (e.g., STCBE-1077), asks to search/create/update Jira issues, search/read/edit Confluence pages, check sprint status, transition tickets, add comments, or any task involving Jira or Confluence data.
---

# Jira & Confluence via MCP_DOCKER

All Jira and Confluence operations go through the `user-MCP_DOCKER` MCP server using `CallMcpTool`.

## How to Call

```
CallMcpTool(
  server: "user-MCP_DOCKER",
  toolName: "<tool_name>",
  arguments: { ... }
)
```

Always read the tool's JSON schema before the first call to confirm required parameters.
Tool schemas live at: `mcps/user-MCP_DOCKER/tools/<tool_name>.json`

## Jira Workflows

### Fetch a ticket

```
toolName: "jira_get_issue"
arguments: { "issue_key": "STCBE-1077" }
```

Add `"fields": "*all"` for all fields, or `"expand": "changelog"` for history.

### Search issues

```
toolName: "jira_search"
arguments: { "jql": "project = STCBE AND assignee = currentUser()", "limit": 20 }
```

### Transition a ticket

1. First get available transitions: `jira_get_transitions` with `issue_key`
2. Then transition: `jira_transition_issue` with `issue_key` and `transition_id`

### Add a comment

```
toolName: "jira_add_comment"
arguments: { "issue_key": "STCBE-1077", "body": "Comment in **Markdown**" }
```

For full Jira tool catalog: read [references/jira-tools.md](references/jira-tools.md)

## Confluence Workflows

### Search pages

```
toolName: "confluence_search"
arguments: { "query": "pluto user sync architecture" }
```

Use CQL for advanced queries: `{ "query": "type=page AND space=STCBE AND label=architecture" }`

### Read a page

By ID:
```
toolName: "confluence_get_page"
arguments: { "page_id": "123456789" }
```

By title + space:
```
toolName: "confluence_get_page"
arguments: { "title": "Pluto Sync Design", "space_key": "STCBE" }
```

For full Confluence tool catalog: read [references/confluence-tools.md](references/confluence-tools.md)

## Important Notes

- The MCP Docker connection may be slow on first call — if you get an empty result or "not found", retry once before reporting failure.
- Set `"update_history": false` on `jira_get_issue` to avoid polluting the user's Jira view history when just reading.
- Use `"convert_to_markdown": true` (default) on `confluence_get_page` to keep token usage low.
- For ticket transitions, always call `jira_get_transitions` first to get valid transition IDs.
