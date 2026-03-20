# Confluence Tools Reference

All tools use `server: "user-MCP_DOCKER"` via `CallMcpTool`.

## Reading

| Tool | Required Args | Description |
|------|--------------|-------------|
| `confluence_search` | `query` | Search pages via text or CQL. Optional: `limit` (1-50), `spaces_filter` |
| `confluence_get_page` | `page_id` OR (`title` + `space_key`) | Get page content. Optional: `include_metadata`, `convert_to_markdown` (default true) |
| `confluence_get_page_children` | `page_id` | Child pages |
| `confluence_get_space_page_tree` | `space_key` | Full page tree |
| `confluence_get_page_history` | `page_id` | Version history |
| `confluence_get_page_diff` | `page_id` | Diff between versions |
| `confluence_get_page_views` | `page_id` | View statistics |
| `confluence_get_page_images` | `page_id` | Images in page |
| `confluence_get_comments` | `page_id` | Page comments |
| `confluence_get_labels` | `page_id` | Page labels |
| `confluence_get_attachments` | `page_id` | Page attachments |
| `confluence_download_attachment` | `page_id`, `attachment_filename` | Download attachment |
| `confluence_download_content_attachments` | `page_id` | Download all attachments |
| `confluence_search_user` | `query` | Search for users |

## Writing

| Tool | Required Args | Description |
|------|--------------|-------------|
| `confluence_create_page` | `space_key`, `title`, `body` | Create page. Optional: `parent_id` |
| `confluence_update_page` | `page_id`, `title`, `body` | Update page content |
| `confluence_delete_page` | `page_id` | Delete page |
| `confluence_move_page` | `page_id`, `target_page_id` | Move page |
| `confluence_add_comment` | `page_id`, `body` | Add comment |
| `confluence_reply_to_comment` | `comment_id`, `body` | Reply to comment |
| `confluence_add_label` | `page_id`, `labels` | Add labels |
| `confluence_upload_attachment` | `page_id`, `file_path` | Upload attachment |
| `confluence_upload_attachments` | `page_id`, `file_paths` | Upload multiple |
| `confluence_delete_attachment` | `attachment_id` | Delete attachment |

## Common CQL Examples

```
type=page AND space=DEV
title~"Meeting Notes"
siteSearch ~ "pluto sync architecture"
label=documentation AND space=STCBE
creator = currentUser() AND lastModified > startOfWeek()
text ~ "user registration" AND space = STCBE
```
