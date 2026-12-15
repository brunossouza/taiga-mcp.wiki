# Configuration

## Credentials

Required when no token is configured:

| Variable | Description |
| --- | --- |
| `TAIGA_URL` | Taiga instance URL |
| `TAIGA_USERNAME` | Username |
| `TAIGA_PASSWORD` | Password |

With a pre-issued token, `TAIGA_API_TOKEN` takes precedence over username and
password. `TAIGA_TOKEN_TYPE` accepts `bearer` or `application`.

## HTTP client

| Variable | Default | Description |
| --- | --- | --- |
| `TAIGA_LANGUAGE` | — | `Accept-Language` value |
| `TAIGA_TIMEOUT` | `60` | Request timeout, in seconds |
| `TAIGA_PAGE_SIZE` | `50` | Items per page |
| `TAIGA_MAX_RETRIES` | `2` | Retries for 429/5xx responses |
| `TAIGA_CONCURRENCY` | `8` | Concurrent requests |
| `TAIGA_MAX_RESPONSE_BYTES` | `8388608` | Response size limit |
| `TAIGA_MAX_PAGINATION_PAGES` | `20` | Page limit for `all=true` |

## Tool policy

| Variable | Default | Effect |
| --- | --- | --- |
| `TAIGA_TOOLSET` | `full` | Use `core` for the 69 main tools |
| `TAIGA_READ_ONLY` | `false` | Blocks write operations |
| `TAIGA_ENABLE_DESTRUCTIVE` | `false` | Enables deletions |
| `TAIGA_DISABLED_TOOLS` | — | Comma-separated tool list |
| `TAIGA_LOG_LEVEL` | `info` | Log filter sent to stderr |

## Uploads

Uploads through `file_path` can only access directories listed in
`TAIGA_ALLOWED_UPLOAD_DIRS`. You can also use `content_base64` with `filename`.

```bash
TAIGA_ALLOWED_UPLOAD_DIRS=/srv/shared:/home/user/attachments
TAIGA_MAX_UPLOAD_BYTES=10485760
```

## HTTP transport

```bash
taiga-mcp --transport http --bind 0.0.0.0:8080
```

The MCP endpoint is `http://localhost:8080/mcp`. Use
`TAIGA_HTTP_ALLOWED_HOSTS` and `TAIGA_HTTP_MAX_BODY_BYTES` to configure host
validation and the request body limit.
