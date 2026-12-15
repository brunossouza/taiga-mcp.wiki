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

### Writes and deletions

`TAIGA_READ_ONLY=true` blocks writes. Deletions require
`TAIGA_ENABLE_DESTRUCTIVE=true`.

### Attachments

Send attachments through `file_path`, subject to `TAIGA_ALLOWED_UPLOAD_DIRS`, or
through `content_base64` with `filename`.

### Legacy names

Legacy names with the `taiga_` prefix remain temporarily accepted in
`tools/call`, but they are not advertised in `tools/list`. Migrate to the
unprefixed names.

## Domains

Tools cover projects, user stories, tasks, issues, epics, milestones, wiki,
memberships, roles, users, taxonomies, custom attributes, search, timeline,
history, webhooks, export/import, and attachments.
