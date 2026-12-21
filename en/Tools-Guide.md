# Tools Guide

The server exposes 189 tools with `TAIGA_TOOLSET=full` and 69 tools in the
`core` set. The complete reference of names, descriptions, and schemas is in
[`docs/tools.md`](https://github.com/brunossouza/taiga-mcp/blob/master/docs/tools.md)
and should be treated as the source of truth.

## Important conventions

### Updates

Updates require the current `version` field. Fetch the resource first, use the
returned version, and retry after a `409` conflict.

### Pagination

Paginated list tools accept `page`, `page_size`, and `all`. Paginated lists use:

```json
{"data": [], "pagination": {}}
```

With `all=true`, the response may be a plain JSON array.

### Filters

Use typed fields when available and `filters` for additional Taiga filters, for
example `{"status__is_closed": false, "assigned_to": 12}`.

### Taxonomies

The `statuses_*` tools use the `resource` field to choose the taxonomy:
`user_story_status`, `task_status`, `issue_status`, `epic_status`
(`/epic-statuses`), `issue_type`, `priority`, `severity`, and `points` (which
requires `value` on create). Bulk reordering uses the resource-specific field,
for example `bulk_epic_statuses`.

### Custom Fields

User stories and tasks may have Custom Fields. Read definitions with
`custom_attributes_list(entity="userstory"|"task", project=<project_id>)` and
current values with `custom_attributes_values_get(entity=..., id=<id>)`. Update
with `custom_attributes_values_update` using the current `version` returned by
`values_get` and `attributes_values` keyed by attribute IDs as strings,
preserving existing values that should not change.

### Watchers on create

`watchers` passed to `epics_create`, `userstories_create`, `tasks_create`,
`issues_create`, `milestones_create`, and `wiki_create` is applied automatically
with a `PATCH` after the `POST`, because Taiga ignores this field on creation.
If the `PATCH` fails, the resource has already been created and the error
message includes its id.

### Writes and deletions

`TAIGA_READ_ONLY=true` blocks writes. Deletions require
`TAIGA_ENABLE_DESTRUCTIVE=true`.

### Attachments

Send attachments through `file_path` (regular file under
`TAIGA_ALLOWED_UPLOAD_DIRS`), or through `content_base64` with `filename`.
Symlinks, directories, and FIFOs are rejected.

### Legacy names

Tools are advertised and called by their canonical names without `taiga_`.
Legacy names such as `taiga_projects_list` are not accepted in `tools/call`;
use `projects_list`. Also use unprefixed names in `TAIGA_DISABLED_TOOLS`:
configurations containing legacy names are rejected at startup.

## Domains

Tools cover projects, user stories, tasks, issues, epics, milestones, wiki,
memberships, roles, users, taxonomies, custom attributes, search, timeline,
history, webhooks, export/import, and attachments.
