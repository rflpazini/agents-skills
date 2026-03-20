# Jira Tools Reference

All tools use `server: "user-MCP_DOCKER"` via `CallMcpTool`.

## Reading

| Tool | Required Args | Description |
|------|--------------|-------------|
| `jira_get_issue` | `issue_key` | Get issue details. Optional: `fields` (default: essentials; `*all` for everything), `expand` (`renderedFields`, `transitions`, `changelog`), `comment_limit` (0-100, default 10) |
| `jira_search` | `jql` | Search via JQL. Optional: `fields`, `limit` (1-50), `start_at`, `projects_filter`, `expand` |
| `jira_get_all_projects` | — | List accessible projects. Optional: `include_archived` |
| `jira_get_transitions` | `issue_key` | Get available status transitions |
| `jira_get_project_issues` | `project_key` | List issues in a project |
| `jira_get_board_issues` | `board_id` | Issues on a board |
| `jira_get_sprint_issues` | `sprint_id` | Issues in a sprint |
| `jira_get_sprints_from_board` | `board_id` | Sprints on a board |
| `jira_get_agile_boards` | — | List agile boards |
| `jira_get_issue_watchers` | `issue_key` | List watchers |
| `jira_get_worklog` | `issue_key` | Get worklogs |
| `jira_get_user_profile` | — | Current user profile |
| `jira_get_link_types` | — | Available link types |
| `jira_get_field_options` | `field_key` | Options for a field |
| `jira_search_fields` | `query` | Search for field definitions |
| `jira_get_project_components` | `project_key` | Components in a project |
| `jira_get_project_versions` | `project_key` | Versions in a project |
| `jira_get_issue_dates` | `issue_key` | Issue date fields |
| `jira_get_issue_images` | `issue_key` | Images in issue |
| `jira_download_attachments` | `issue_key` | Download attachments |
| `jira_get_issue_development_info` | `issue_key` | Dev info (branches, PRs, commits) |
| `jira_get_issues_development_info` | `issue_keys` | Batch dev info |
| `jira_batch_get_changelogs` | `issue_keys` | Batch changelogs |

## Writing

| Tool | Required Args | Description |
|------|--------------|-------------|
| `jira_create_issue` | `project_key`, `summary`, `issue_type` | Create issue. Optional: `description`, `assignee`, `labels`, `priority`, `components`, `additional_fields` |
| `jira_update_issue` | `issue_key`, `fields` | Update fields (JSON string). Optional: `additional_fields`, `components`, `attachments` |
| `jira_transition_issue` | `issue_key`, `transition_id` | Change status. Use `jira_get_transitions` first to get IDs. Optional: `fields`, `comment` |
| `jira_add_comment` | `issue_key`, `body` | Add comment (Markdown). Optional: `visibility`, `public` |
| `jira_edit_comment` | `issue_key`, `comment_id`, `body` | Edit comment |
| `jira_delete_issue` | `issue_key` | Delete issue |
| `jira_create_issue_link` | `type_name`, `inward_issue_key`, `outward_issue_key` | Link issues |
| `jira_remove_issue_link` | `link_id` | Remove link |
| `jira_link_to_epic` | `issue_key`, `epic_key` | Link to epic |
| `jira_add_watcher` | `issue_key`, `watcher` | Add watcher |
| `jira_remove_watcher` | `issue_key`, `watcher` | Remove watcher |
| `jira_add_worklog` | `issue_key`, `time_spent` | Log work |
| `jira_create_sprint` | `board_id`, `name` | Create sprint |
| `jira_update_sprint` | `sprint_id` | Update sprint |
| `jira_add_issues_to_sprint` | `sprint_id`, `issue_keys` | Move issues to sprint |
| `jira_create_version` | `project_key`, `name` | Create version |
| `jira_batch_create_versions` | `versions` | Batch create versions |
| `jira_batch_create_issues` | `issues` | Batch create issues |
| `jira_create_remote_issue_link` | `issue_key`, `url`, `title` | Add remote link |

## Common JQL Examples

```
project = STCBE AND status = "In Progress"
assignee = currentUser() AND updated >= -7d
project = STCBE AND issuetype = Bug AND priority = High
labels = Convergence AND project = STCBE
parent = STCBE-1000
sprint in openSprints()
```
