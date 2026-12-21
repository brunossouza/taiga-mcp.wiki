# Solução de problemas

## Falha de autenticação

Confirme `TAIGA_URL` e, sem token, `TAIGA_USERNAME` e `TAIGA_PASSWORD`. Se usar
token, confirme `TAIGA_API_TOKEN` e `TAIGA_TOKEN_TYPE` (padrão `bearer`). O token
tem prioridade sobre usuário e senha.

## A tool de escrita foi bloqueada

Verifique se `TAIGA_READ_ONLY=true`. Para exclusões, habilite explicitamente
`TAIGA_ENABLE_DESTRUCTIVE=true`.

## Nome de tool não reconhecido ou erro na inicialização

Use nomes sem o prefixo `taiga_` nas chamadas MCP, por exemplo `projects_list`.
Se `TAIGA_DISABLED_TOOLS` contiver nomes legados, como `taiga_projects_delete`,
o servidor não inicia: substitua-os pelos nomes canônicos, como
`projects_delete`.

## Conflito ao atualizar

Atualizações usam controle de concorrência otimista. Releia o recurso para obter
o `version` atual e envie esse valor no update.

## Upload rejeitado

Para `file_path`, o caminho precisa estar dentro de um dos diretórios de
`TAIGA_ALLOWED_UPLOAD_DIRS` (vazio desabilita esse modo) e apontar para um arquivo
regular; symlinks, diretórios e FIFOs são rejeitados. Alternativamente, envie
`content_base64` e `filename` (obrigatório). Verifique também `TAIGA_MAX_UPLOAD_BYTES`.

## Erro no transporte HTTP

Confirme que o cliente está usando `/mcp`, que o processo está escutando no bind
esperado e que o valor do header `Host` está em `TAIGA_HTTP_ALLOWED_HOSTS`.
Requisições de navegador com header `Origin` são rejeitadas de propósito; use um
cliente MCP sem `Origin`. Verifique também `TAIGA_HTTP_MAX_BODY_BYTES`.

## Resposta grande rejeitada

O cliente aborta respostas cujo `Content-Length` ou corpo em streaming exceda
`TAIGA_MAX_RESPONSE_BYTES` (padrão 8 MiB), inclusive comprimidas. Aumente o limite
apenas se o Taiga precisar retornar payloads maiores.

## Aviso de HTTP sem TLS

Se `TAIGA_URL` usa `http://` com credenciais ou token, o servidor registra um aviso
em stderr. Use `https://` ou restrinja a rede entre o servidor e o Taiga.

## Erro ao aplicar watchers após criar

O Taiga ignora `watchers` no `POST`; o servidor aplica os ids com um `PATCH`
logo após a criação. Se o erro indicar que o recurso foi criado mas o `PATCH`
falhou, o recurso existe e a mensagem traz o id. Confirme que os ids são de
membros do projeto e atualize o recurso com `*_update` (usando o `version`
atual) enviando `watchers`.

## Logs

Logs são enviados para stderr, não para stdout. Ajuste `TAIGA_LOG_LEVEL` para
investigar problemas sem corromper o fluxo JSON-RPC do transporte stdio.
