# Configuração

## Credenciais

Obrigatórias quando não houver token:

| Variável | Descrição |
| --- | --- |
| `TAIGA_URL` | URL da instância Taiga |
| `TAIGA_USERNAME` | Usuário |
| `TAIGA_PASSWORD` | Senha |

Com token pré-emitido, `TAIGA_API_TOKEN` tem prioridade sobre usuário e senha.
`TAIGA_TOKEN_TYPE` aceita `bearer` ou `application`.

## Cliente HTTP

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `TAIGA_LANGUAGE` | — | Valor de `Accept-Language` |
| `TAIGA_TIMEOUT` | `60` | Timeout por requisição, em segundos |
| `TAIGA_PAGE_SIZE` | `50` | Itens por página |
| `TAIGA_MAX_RETRIES` | `2` | Tentativas para respostas 429/5xx |
| `TAIGA_CONCURRENCY` | `8` | Requisições simultâneas |
| `TAIGA_MAX_RESPONSE_BYTES` | `8388608` | Limite de resposta |
| `TAIGA_MAX_PAGINATION_PAGES` | `20` | Limite de páginas para `all=true` |

## Política de tools

| Variável | Padrão | Efeito |
| --- | --- | --- |
| `TAIGA_TOOLSET` | `full` | Use `core` para o conjunto de 69 tools principais |
| `TAIGA_READ_ONLY` | `false` | Bloqueia operações de escrita |
| `TAIGA_ENABLE_DESTRUCTIVE` | `false` | Habilita exclusões |
| `TAIGA_DISABLED_TOOLS` | — | Lista de tools separada por vírgula |
| `TAIGA_LOG_LEVEL` | `info` | Filtro de logs enviados para stderr |

## Uploads

Uploads por `file_path` só podem acessar diretórios em `TAIGA_ALLOWED_UPLOAD_DIRS`.
Também é possível usar `content_base64` com `filename`.

```bash
TAIGA_ALLOWED_UPLOAD_DIRS=/srv/shared:/home/user/attachments
TAIGA_MAX_UPLOAD_BYTES=10485760
```

## Transporte HTTP

```bash
taiga-mcp --transport http --bind 0.0.0.0:8080
```

O endpoint MCP será `http://localhost:8080/mcp`. Para ajustar a validação de host
e o limite de corpo, use `TAIGA_HTTP_ALLOWED_HOSTS` e `TAIGA_HTTP_MAX_BODY_BYTES`.
