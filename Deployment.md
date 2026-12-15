# Implantação

## Streamable HTTP

```bash
taiga-mcp --transport http --bind 127.0.0.1:8080
```

Ao publicar o serviço fora do host local, configure `TAIGA_HTTP_ALLOWED_HOSTS`
com o hostname público e limite a porta à interface necessária.

## Podman

```bash
cp .env.example .env
# preencha as credenciais no .env
podman build -t taiga-mcp:latest .
podman run --rm -p 8080:8080 --env-file .env taiga-mcp:latest
```

Com compose:

```bash
podman compose up --build -d
```

## Docker

```bash
docker compose up --build -d
```

A imagem usa usuário não-root (`uid 10001`) e transporte HTTP por padrão.
Não inclua `.env` ou credenciais na imagem, em commits ou em logs.

## Binários publicados

Binários para Linux, macOS e Windows ficam disponíveis na página de
[Releases](https://github.com/brunossouza/taiga-mcp/releases).
