# Configuração

## Credenciais

`TAIGA_URL` é sempre obrigatória. Sem token, `TAIGA_USERNAME` e `TAIGA_PASSWORD`
também são obrigatórias:

| Variável | Obrigatoriedade | Descrição |
| --- | --- | --- |
| `TAIGA_URL` | Sempre | URL da instância Taiga |
| `TAIGA_USERNAME` | Sem token | Usuário |
| `TAIGA_PASSWORD` | Sem token | Senha |
| `TAIGA_API_TOKEN` | Alternativa a usuário/senha | Token pré-emitido; tem prioridade sobre usuário e senha |
| `TAIGA_TOKEN_TYPE` | Não (`bearer`) | Esquema do token: `bearer` ou `application` |

Use `https://` em `TAIGA_URL`. Com `http://` e credenciais ou token configurados,
o servidor registra aviso em stderr de que os segredos trafegam sem TLS.

## Cliente HTTP

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `TAIGA_LANGUAGE` | — | Valor de `Accept-Language` |
| `TAIGA_TIMEOUT` | `60` | Timeout por requisição, em segundos |
| `TAIGA_PAGE_SIZE` | `50` | Itens por página |
| `TAIGA_MAX_RETRIES` | `2` | Retentativas para 429 e para 5xx em métodos idempotentes (`GET`/`PUT`/`DELETE`), com `Retry-After` ou backoff |
| `TAIGA_CONCURRENCY` | `8` | Requisições simultâneas |
| `TAIGA_MAX_RESPONSE_BYTES` | `8388608` | Limite de resposta (8 MiB), verificado em `Content-Length` e durante o streaming |
| `TAIGA_MAX_PAGINATION_PAGES` | `20` | Limite de páginas para `all=true` |

## Política de tools

| Variável | Padrão | Efeito |
| --- | --- | --- |
| `TAIGA_TOOLSET` | `full` | Use `core` para o conjunto de 69 tools principais |
| `TAIGA_READ_ONLY` | `false` | Bloqueia operações de escrita |
| `TAIGA_ENABLE_DESTRUCTIVE` | `false` | Habilita exclusões |
| `TAIGA_DISABLED_TOOLS` | — | Nomes canônicos de tools separados por vírgula, sem `taiga_` |
| `TAIGA_LOG_LEVEL` | `info` | Filtro de logs enviados para stderr |

Por exemplo, `TAIGA_DISABLED_TOOLS=projects_delete,issues_delete` desabilita
essas duas tools. Nomes legados como `taiga_projects_delete` são rejeitados na
inicialização, evitando que uma tool permaneça habilitada por engano.

## Uploads

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `TAIGA_ALLOWED_UPLOAD_DIRS` | vazio | Diretórios permitidos para `file_path`, separados por `:`. Vazio desabilita uploads por `file_path` |
| `TAIGA_MAX_UPLOAD_BYTES` | `10485760` | Tamanho máximo do arquivo/anexo (10 MiB) |

Uploads por `file_path` só podem acessar diretórios em `TAIGA_ALLOWED_UPLOAD_DIRS`
e precisam ser arquivos regulares (symlinks, diretórios e FIFOs são rejeitados).
O arquivo é aberto uma única vez, validado no descritor aberto e lido até
`TAIGA_MAX_UPLOAD_BYTES`. Também é possível usar `content_base64` com `filename`.

```bash
TAIGA_ALLOWED_UPLOAD_DIRS=/srv/shared:/home/user/attachments
TAIGA_MAX_UPLOAD_BYTES=10485760
```

## Transporte HTTP

```bash
taiga-mcp --transport http --bind 0.0.0.0:8080
```

O endpoint MCP será `http://localhost:8080/mcp`.

O transporte valida `Host` (anti DNS rebinding), rejeita requisições de navegador
com header `Origin` e limita o corpo por requisição. Não há autenticação própria
do servidor MCP; exponha apenas em rede privada ou atrás de proxy autenticado.

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `TAIGA_HTTP_ALLOWED_HOSTS` | loopback + host do bind | Hosts aceitos no header `Host`, separados por vírgula |
| `TAIGA_HTTP_MAX_BODY_BYTES` | `8388608` | Limite de corpo por requisição (8 MiB) |
