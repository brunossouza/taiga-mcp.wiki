# Changelog

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and [SemVer](https://semver.org/) versioning.

## [4.0.0] - 2026-12-21

### Removed

- **Breaking:** tool aliases prefixed with `taiga_` are no longer accepted in
  `tools/call`. `TAIGA_DISABLED_TOOLS` also rejects names with this prefix at
  startup; use canonical names such as `projects_delete`.

### Changed

- The `taiga` skill details planning, assignees, tasks, and Custom Fields for
  creating, starting, and completing user stories.

## [3.1.2] - 2026-12-17

### Fixed

- `projects_delete_tag` now requires `TAIGA_ENABLE_DESTRUCTIVE=true`, using the
  same destructive guard as other deletions; the tool description, catalog
  snapshot, and `docs/tools.md` were updated.

## [3.1.1] - 2026-12-17

### Fixed

- `TAIGA_MAX_RESPONSE_BYTES` is now enforced on `Content-Length` and while
  streaming the body, aborting oversized or compressed responses before
  buffering the entire payload.
- Uploads via `file_path` open the file once, validate regular-file type and size
  on the opened descriptor, and read in bounded fashion (symlinks are rejected
  and FIFOs do not block on Unix).
- HTTP requests carrying a browser `Origin` header are rejected by the Streamable
  HTTP transport origin validation.
- Non-UTF-8 environment variables are ignored instead of causing a panic at
  startup.

### Changed

- `TAIGA_URL` using `http://` with credentials or token now logs a warning to
  stderr that secrets are sent without TLS.
- `TAIGA_ALLOWED_UPLOAD_DIRS` requires a strict descendant of the allowed
  directory.
- README, `SECURITY.md`, and the wiki document response, upload, HTTP transport,
  and HTTPS hardening.

### Documentation

- The `taiga` skill clarifies Custom Fields handling for user stories and tasks
  (definitions, current values, `version`, and preserving existing values) and
  the task creation flow after creating the user story.

## [3.1.0] - 2026-12-16

### Added

- `epic_status` value in `TaxonomyResource`, enabling `statuses_list`,
  `statuses_create`, `statuses_get`, `statuses_update`, `statuses_delete`, and
  `statuses_bulk_update_order` for `/epic-statuses` (bulk field
  `bulk_epic_statuses`).

### Fixed

- The `watchers` parameter in create tools (`epics_create`,
  `userstories_create`, `tasks_create`, `issues_create`, `milestones_create`,
  and `wiki_create`) is now applied with a `PATCH` after creation, because
  Taiga ignores `watchers` on `POST`.

## [3.0.0] - 2026-12-15

### Changed

- **Breaking:** all 189 tools are now advertised without the `taiga_` prefix
  (`projects_list`, `userstories_create`, etc.). Legacy names remain
  temporarily accepted only as aliases in `tools/call`.

## [2.1.0] - 2026-12-14

### Changed

- Tool descriptions and the `taiga` skill clarify contracts: paginated list
  envelopes versus plain arrays (`all=true` or without pagination metadata),
  `project` as a numeric id in regular tools versus a slug in resolvers, using
  `*_get_by_ref` instead of resolver + get, the format of objects returned by
  `resolver_*`, task refs separate from user story refs, and the `text`
  parameter of `search`.
- `docs/tools.md` and the signature snapshot updated for the new descriptions.
- `README.md` and `docs/STABILITY.md` explicitly document the format of
  unpaginated lists.

### Fixed

- 404 errors from `/resolver` now include guidance about the project slug and
  the correct entity/tool, instead of only returning Taiga's empty body.
- Regression tests for list response formats (paginated, without pagination
  metadata, and `all=true`) and for the resolver 404 message.

## [2.0.0] - 2026-12-14

### Added

- Optional `milestone_id` field in `tasks_bulk_create` (required by Taiga's
  current bulk endpoint) and `move_to` in `statuses_delete`, sent as the
  `moveTo` query parameter.
- Optional ordering fields (`milestone_id`, `after_userstory_id`,
  `before_userstory_id`) in backlog reorder and `status_id`, `swimlane_id`,
  `after_userstory_id`, and `before_userstory_id` in kanban reorder.

### Changed

- **Breaking:** `userstories_bulk_update_backlog_order`,
  `userstories_bulk_update_sprint_order`, and
  `userstories_bulk_update_kanban_order` now take `bulk_userstories` as a list
  of IDs (replacing `bulk_stories` with `{us_id, order}`), aligned with the
  Taiga API. Kanban requires `status_id` and sprint requires `milestone_id`;
  sprint reorder uses `/userstories/bulk_update_backlog_order`.
- **Breaking:** the `points` field of `userstories_create` and
  `userstories_update` now maps `role_id -> points_id` (integers), matching
  Taiga's `RolePointsField`.
- `project_import` sends the dump as a multipart file `dump.json` in the
  `dump` field, the format required by the backend.
- Signature snapshot and `docs/tools.md` updated.

### Fixed

- Creates and bulk creates (`*_create` and `*_bulk_create`) omit unset optional
  fields instead of serializing them as `null`, avoiding HTTP 500 (`watchers`)
  and HTTP 400 (`us_order`, `taskboard_order`) errors in Taiga.
- `tasks_bulk_create` maps `user_story_id` to `us_id`.
- `epics_related_userstories_add` includes the `epic` id in the request body.
- `statuses_delete` sends the `moveTo` parameter, required to remove taxonomy
  items.
- Regression tests for exact create, bulk, ordering, taxonomy, epic, import,
  and user story points request bodies.

## [1.1.0] - 2026-12-14

### Added

- Explicit MCP annotations (`readOnlyHint`, `destructiveHint`,
  `idempotentHint`, and `openWorldHint`) on all 189 tools, allowing hosts to
  warn about side effects before execution.
- Conformance test that invokes all 189 tools via stdio and validates the
  expected method, path, query, and body against Taiga (`tests/tool_calls.rs`).
- `AGENTS.md` with instructions for agent sessions in the repository.

### Changed

- `docs/STABILITY.md` now includes MCP annotations in the public contract.
- Signature snapshot and stdio conformance test now require all four
  annotations on every tool.

## [1.0.4] - 2026-12-11

### Fixed

- Partial updates (`*_update`) now send only the provided fields in `PATCH`.
  Taiga treats `PATCH` as a partial update and returns an error when it receives
  `null` for unchanged fields; previously the MCP sent `null` for every unset
  `Option` field in the 13 update calls.
- Regression tests validating the exact `PATCH` body for user story, task, and
  wiki updates.

### Documentation

- `taiga` skill describing the `criar`, `puxar`, and `concluir` flows over the
  `*` tools, with a preview and explicit confirmation before any write.

## [1.0.3] - 2026-12-10

### CI

- Release workflow split into `build` (5-target matrix publishing artifacts)
  and `publish` (single job that creates/updates the release, uploads the 10
  files, and decides "Latest"). Eliminates concurrent release creation by 5
  jobs.
- Publishing now uses `gh release` (CLI, no third-party action), with
  `--clobber` for idempotent reruns.
- `--verify-tag` ensures the release is only created for the tag that triggered
  the run.

## [1.0.2] - 2026-12-10

### CI

- Release workflow extracts release notes from the corresponding `CHANGELOG.md`
  section and publishes them in the release body (`body_path`), ending empty-body
  releases.
- Actions updated to Node 24 runtime: `actions/checkout@v7`,
  `Swatinem/rust-cache@v2.9.3`, and `softprops/action-gh-release@v3`.
- The "Latest" marker is now decided by version: only the highest stable version
  receives `--latest`, so pushing several tags at once no longer elects an older
  version as newest.
- Pre-release tags (`-rc.`, `-beta.`, `-alpha.`) are published as prereleases
  and never become latest.
- Per-tag concurrency in the release workflow.

## [1.0.1] - 2026-12-10

### Documentation

- README gains a `mise` installation section (`mise use -g github:brunossouza/taiga-mcp`
  and `mise use github:brunossouza/taiga-mcp`), validated against release 1.0.0.
- Installation reorganized into three paths: mise, cargo, and prebuilt binaries.
- Note about `minimum_release_age` hiding newly published releases.

## [1.0.0] - 2026-12-10

First stable release. The public surface (names, descriptions, and JSON Schemas
of the 189 tools, environment variables, and flags) becomes a contract versioned
by SemVer.

### Added

- `docs/STABILITY.md`: what is public, change classification (MINOR vs. MAJOR),
  deprecation policy, and verification mechanisms.
- `docs/tools.md`: reference of the 189 tools generated from the catalog, with
  a sync test (`UPDATE_DOCS=1 cargo test --test docs`).
- `SECURITY.md`: security model, deployment recommendations, and reporting
  channel.
- `tests/docs.rs` test that fails when the reference is out of sync with the
  catalog.

### Frozen

- Names of the 189 tools (`*`).
- Input JSON Schema of each tool (fields, types, required fields, enums).
- Response format: plain JSON; `data`/`pagination` envelope in paginated lists.
- Documented environment variables and flags.

### Changed

- `CONTRIBUTING.md` now describes the post-1.0 SemVer workflow (breaking = MAJOR).
- README promotes `docs/tools.md` to the official reference and points to the
  stability policy.

## [0.8.1] - 2026-12-10

### Changed

- Packaging now targets Podman as the primary runtime: `Containerfile` (symlink
  to `Dockerfile`), `compose.yaml` (compatible with `podman-compose`,
  `podman compose`, and `docker compose`), and an untagged image
  (`taiga-mcp:latest`).
- README documents flows with `podman build`, `podman run`, `podman compose`,
  and `podman-compose`.

## [0.8.0] - 2026-12-10

### Added

- Golden snapshot of the 189 tool signatures (`tests/snapshots/tools.json`),
  with explicit update via `UPDATE_SNAPSHOTS=1`. Serves as the contract for
  freezing signatures in 1.0.0.
- MCP conformance test running the real binary over stdio (`tests/stdio.rs`):
  handshake, server instructions, `tools/list`, and tool error without network.
- Optional E2E test against a live Taiga instance (`tests/e2e.rs`) and
  `scripts/e2e.sh`: project → user story (OCC update) → task → issue → stats →
  search → cleanup.
- Test layers section in the README.

### Changed

- `tokio` now enables `process` and `io-util` for process tests.

## [0.7.0] - 2026-12-10

### Added

- Streamable HTTP transport at `/mcp` (`--transport http --bind ...`), with
  sessions managed by `rmcp`'s `LocalSessionManager`.
- `Host` validation (`--allowed-hosts` / `TAIGA_HTTP_ALLOWED_HOSTS`), body limit
  (`--max-body-bytes` / `TAIGA_HTTP_MAX_BODY_BYTES`), and graceful shutdown on
  SIGINT/SIGTERM.
- Multi-stage `Dockerfile` with `cargo-chef`, non-root image, and
  `docker-compose.yml`.
- Release workflow publishing Linux (x86_64/aarch64), macOS (x86_64/aarch64),
  and Windows binaries with SHA-256 checksums.
- HTTP transport integration tests (initialize, session, and `tools/list`) and
  forged `Host` rejection test.

### Changed

- `--transport` now accepts `stdio` and `http` (previously only stdio existed).

## [0.6.0] - 2026-12-10

### Added

- History and comments (6 tools): user story/task/issue/wiki history, comment
  creation with `version` (OCC), version listing, editing, deletion, and
  restoration.
- Webhooks (9 tools): CRUD, test delivery, delivery logs, inspection, and
  resend.
- Export/Import (2 tools): project export and import via `load_dump`.
- 9 new integration tests covering history, comments, webhooks, and
  export/import.

### Changed

- Exposed set grows from 172 to 189 tools.
- `webhooks_delete` requires `TAIGA_ENABLE_DESTRUCTIVE`; comments are reversible
  (delete/restore) and only require writes enabled.

## [0.5.0] - 2026-12-10

### Added

- Taxonomies (6 tools): CRUD + bulk reordering for user story, task, and issue
  statuses, issue types, priorities, severities, and points, with a `resource`
  enum and a resource-specific bulk field.
- Custom attributes (7 tools): definitions (CRUD) and values (`values_get`,
  `values_update` with `version`) for epic, userstory, task, and issue.
- Resolver (7 tools): project by slug, user story/issue/task/epic refs, and
  milestone and wiki slugs.
- Search (1 tool) and Timeline (3 tools: user, profile, and project).
- 8 new integration tests covering taxonomies, custom attributes, resolver,
  search, and timeline.

### Changed

- Exposed set grows from 148 to 172 tools.

## [0.4.0] - 2026-12-10

### Added

- Wiki (18 tools): pages (CRUD, `by_slug`, watch/unwatch/watchers), navigation
  (`wiki-links` CRUD), and attachments (list + create/update/delete).
- Memberships (6 tools): list, invite, get, role change, removal, and bulk
  invite.
- Roles (5 tools): CRUD with permissions, order, and `computable` flag.
- Users (8 tools): list, get, `me`, stats, liked, voted, watched, and contacts.
- 8 new integration tests covering wiki, roles, memberships, and users.

### Changed

- Exposed set grows from 111 to 148 tools.
- `wiki_update` requires `version` (OCC).
- `memberships_delete` is treated as a reversible operation (only requires
  `TAIGA_READ_ONLY` off); `roles_delete`, `wiki_delete`, and
  `wiki_links_delete` require `TAIGA_ENABLE_DESTRUCTIVE`.

## [0.3.0] - 2026-12-10

### Added

- Epics (23 tools): CRUD, `get_by_ref`, bulk create, `filters_data`, votes,
  watch/unwatch/watchers, attachments (list/get/create/update/delete).
- Epic ↔ user story relationship:
  `related_userstories_{list,add,remove,bulk_create}`.
- Milestones/sprints (9 tools): list (with `closed` filter), create, get,
  update, delete, stats, watch/unwatch/watchers.
- `project__slug` filter in epics.
- 8 new integration tests with `wiremock` (creation, OCC conflict, user story
  relation, milestones, destructive gate).

### Changed

- Exposed set grows from 79 to 111 tools.

## [0.2.0] - 2026-12-10

### Added

- Upload, edit, and delete attachments for user stories, tasks, and issues
  (9 tools: `{userstories,tasks,issues}_attachment_{create,update,delete}`).
- Upload via `file_path` restricted to `TAIGA_ALLOWED_UPLOAD_DIRS` (path
  traversal protection) or via `content_base64`, including `data:` URI prefix.
- Size limit (`TAIGA_MAX_UPLOAD_BYTES`), MIME inference by extension, and
  automatic `filename` from the path.
- Attachment deletion respects `TAIGA_ENABLE_DESTRUCTIVE`; creation/editing
  respects `TAIGA_READ_ONLY`.
- 13 new tests (10 wiremock integration tests, 3 MIME/base64 unit tests).

### Changed

- Exposed set grows from 70 to 79 tools (`EXTRA_TOOLS` now includes the 9
  attachment tools).

## [0.1.0] - 2026-12-10

### Added

- MCP server (`rmcp` 3.13) with stdio transport and 70 tools.
- Parity set with the reference server (69 tools):
  - Projects: CRUD, slug, stats, tags, like/unlike, watch/unwatch, fans,
    watchers.
  - User stories: CRUD, `get_by_ref`, bulk create, ordering
    (backlog/sprint/kanban), filters, votes, watch, attachments (list/get).
  - Tasks: CRUD, `get_by_ref`, bulk create, filters, votes, watch, attachments
    (list/get).
  - Issues: CRUD, `get_by_ref`, bulk create, filters, votes, watch, attachments
    (list/get).
- Extra: `userstories_bulk_update_milestone`.
- HTTP client with login, automatic refresh on 401, single-flight
  authentication, retry on 429/5xx, `Retry-After`, backoff with jitter, and
  concurrency semaphore.
- Optimistic concurrency: `version` required in updates; 409 becomes an
  actionable error.
- Pagination via `x-pagination-*` and `all=true` mode with a configurable cap.
- Typed filters + `filters` escape hatch for `__` parameters.
- `TAIGA_READ_ONLY` and `TAIGA_ENABLE_DESTRUCTIVE` policies.
- Environment configuration with secrets masked in `Debug`.
- 32 tests (unit, `wiremock`, tool parity) and CI (fmt, clippy, test, MSRV 1.88).
- Documentation: README, CONTRIBUTING (Git Flow + SemVer), `.env.example`.

### Notes

- HTTP transport (Streamable HTTP) will be added in a future release (MINOR).
- Attachment upload/download and remaining domains arrive in upcoming MINORs.
