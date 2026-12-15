# Deployment

## Streamable HTTP

```bash
taiga-mcp --transport http --bind 127.0.0.1:8080
```

When publishing the service outside the local host, set
`TAIGA_HTTP_ALLOWED_HOSTS` to the public hostname and bind the port only to the
required interface.

## Podman

```bash
cp .env.example .env
# fill in credentials in .env
podman build -t taiga-mcp:latest .
podman run --rm -p 8080:8080 --env-file .env taiga-mcp:latest
```

With compose:

```bash
podman compose up --build -d
```

## Docker

```bash
docker compose up --build -d
```

The image runs as a non-root user (`uid 10001`) and uses HTTP transport by
default. Do not include `.env` or credentials in the image, commits, or logs.

## Published binaries

Binaries for Linux, macOS, and Windows are available on the
[Releases](https://github.com/brunossouza/taiga-mcp/releases) page.
