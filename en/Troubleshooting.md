# Troubleshooting

## Authentication failure

Confirm `TAIGA_URL` and, without a token, `TAIGA_USERNAME` and `TAIGA_PASSWORD`.
If using a token, confirm `TAIGA_API_TOKEN` and `TAIGA_TOKEN_TYPE` (default
`bearer`). The token takes precedence over username and password.

## A write tool was blocked

Check whether `TAIGA_READ_ONLY=true`. Deletions additionally require
`TAIGA_ENABLE_DESTRUCTIVE=true`.

## Tool name not recognized or startup error

Use names without the `taiga_` prefix in MCP calls, for example `projects_list`.
If `TAIGA_DISABLED_TOOLS` contains legacy names such as `taiga_projects_delete`,
the server will not start: replace them with canonical names such as
`projects_delete`.

## Update conflict

Updates use optimistic concurrency control. Fetch the resource again to obtain
the current `version` and include it in the update.

## Upload rejected

For `file_path`, the path must be inside one of the directories in
`TAIGA_ALLOWED_UPLOAD_DIRS` (empty disables this mode) and must point to a regular
file; symlinks, directories, and FIFOs are rejected. Alternatively, send
`content_base64` and `filename` (required). Also check `TAIGA_MAX_UPLOAD_BYTES`.

## HTTP transport error

Confirm that the client uses `/mcp`, that the process is listening on the
expected bind address, and that the `Host` header is allowed by
`TAIGA_HTTP_ALLOWED_HOSTS`. Browser requests carrying an `Origin` header are
rejected by design; use an MCP client that does not send `Origin`. Also check
`TAIGA_HTTP_MAX_BODY_BYTES`.

## Oversized response rejected

The client aborts responses whose `Content-Length` or streamed body exceeds
`TAIGA_MAX_RESPONSE_BYTES` (default 8 MiB), including compressed responses. Raise
the limit only if Taiga needs to return larger payloads.

## Plain HTTP warning

If `TAIGA_URL` uses `http://` with credentials or a token, the server logs a
warning to stderr. Use `https://` or restrict the network between the server and
Taiga.

## Error applying watchers after creation

Taiga ignores `watchers` on `POST`; the server applies the ids with a `PATCH`
right after creation. If the error says the resource was created but the
`PATCH` failed, the resource exists and the message includes its id. Make sure
the ids belong to project members and update the resource with `*_update`
(using the current `version`) sending `watchers`.

## Logs

Logs are sent to stderr, not stdout. Adjust `TAIGA_LOG_LEVEL` when investigating
issues without corrupting the JSON-RPC stream over stdio.
