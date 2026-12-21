# Configuration

## Credentials

`TAIGA_URL` is always required. Without a token, `TAIGA_USERNAME` and
`TAIGA_PASSWORD` are also required:

| Variable | Requirement | Description |
| --- | --- | --- |
| `TAIGA_URL` | Always | Taiga instance URL |
| `TAIGA_USERNAME` | Without token | Username |
| `TAIGA_PASSWORD` | Without token | Password |
| `TAIGA_API_TOKEN` | Alternative to username/password | Pre-issued token; takes precedence over username and password |
| `TAIGA_TOKEN_TYPE` | No (`bearer`) | Token scheme: `bearer` or `application` |

Use `https://` in `TAIGA_URL`. With `http://` and credentials or token configured,
the server logs a warning to stderr that secrets are sent without TLS.

## HTTP client

| Variable | Default | Description |
| --- | --- | --- |
| `TAIGA_LANGUAGE` | — | `Accept-Language` value |
| `TAIGA_TIMEOUT` | `60` | Request timeout, in seconds |
| `TAIGA_PAGE_SIZE` | `50` | Items per page |
| `TAIGA_MAX_RETRIES` | `2` | Retries for 429 and for 5xx on idempotent methods (`GET`/`PUT`/`DELETE`), using `Retry-After` or backoff |
| `TAIGA_CONCURRENCY` | `8` | Concurrent requests |
| `TAIGA_MAX_RESPONSE_BYTES` | `8388608` | Response size limit (8 MiB), enforced on `Content-Length` and while streaming |
| `TAIGA_MAX_PAGINATION_PAGES` | `20` | Page limit for `all=true` |

## Tool policy

| Variable | Default | Effect |
| --- | --- | --- |
| `TAIGA_TOOLSET` | `full` | Use `core` for the 69 main tools |
| `TAIGA_READ_ONLY` | `false` | Blocks write operations |
| `TAIGA_ENABLE_DESTRUCTIVE` | `false` | Enables deletions |
| `TAIGA_DISABLED_TOOLS` | — | Comma-separated canonical tool names without `taiga_` |
| `TAIGA_LOG_LEVEL` | `info` | Log filter sent to stderr |

For example, `TAIGA_DISABLED_TOOLS=projects_delete,issues_delete` disables
those two tools. Legacy names such as `taiga_projects_delete` are rejected at
startup, preventing a tool from being left enabled accidentally.

## Uploads

| Variable | Default | Description |
| --- | --- | --- |
| `TAIGA_ALLOWED_UPLOAD_DIRS` | empty | Directories allowed for `file_path`, separated by `:`. Empty disables uploads via `file_path` |
| `TAIGA_MAX_UPLOAD_BYTES` | `10485760` | Maximum file/attachment size (10 MiB) |

Uploads through `file_path` can only access directories listed in
`TAIGA_ALLOWED_UPLOAD_DIRS` and must target regular files (symlinks, directories,
and FIFOs are rejected). The file is opened once, validated on the opened
descriptor, and read up to `TAIGA_MAX_UPLOAD_BYTES`. You can also use
`content_base64` with `filename`.

```bash
TAIGA_ALLOWED_UPLOAD_DIRS=/srv/shared:/home/user/attachments
TAIGA_MAX_UPLOAD_BYTES=10485760
```

## HTTP transport

```bash
taiga-mcp --transport http --bind 0.0.0.0:8080
```

The MCP endpoint is `http://localhost:8080/mcp`.

The transport validates `Host` (anti DNS rebinding), rejects browser requests
carrying an `Origin` header, and limits the request body. There is no built-in
authentication for the MCP server; expose it only on a private network or behind
an authenticated proxy.

| Variable | Default | Description |
| --- | --- | --- |
| `TAIGA_HTTP_ALLOWED_HOSTS` | loopback + bind host | Hosts accepted in the `Host` header, comma-separated |
| `TAIGA_HTTP_MAX_BODY_BYTES` | `8388608` | Request body limit (8 MiB) |
