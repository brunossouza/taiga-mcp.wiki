# Solução de problemas

## Falha de autenticação

Confirme `TAIGA_URL` e, sem token, `TAIGA_USERNAME` e `TAIGA_PASSWORD`. Se usar
token, confirme `TAIGA_API_TOKEN` e `TAIGA_TOKEN_TYPE` (padrão `bearer`). O token
tem prioridade sobre usuário e senha.

## A tool de escrita foi bloqueada

Verifique se `TAIGA_READ_ONLY=true`. Para exclusões, habilite explicitamente
`TAIGA_ENABLE_DESTRUCTIVE=true`.

## Conflito ao atualizar

Atualizações usam controle de concorrência otimista. Releia o recurso para obter
o `version` atual e envie esse valor no update.

## Upload rejeitado

Para `file_path`, o caminho precisa estar dentro de um dos diretórios de
`TAIGA_ALLOWED_UPLOAD_DIRS` (vazio desabilita esse modo). Alternativamente, envie
`content_base64` e `filename` (obrigatório). Verifique também `TAIGA_MAX_UPLOAD_BYTES`.

## Erro no transporte HTTP

Confirme que o cliente está usando `/mcp`, que o processo está escutando no bind
esperado e que o valor do header `Host` está em `TAIGA_HTTP_ALLOWED_HOSTS`.

## Erro ao aplicar watchers após criar

O Taiga ignora `watchers` no `POST`; o servidor aplica os ids com um `PATCH`
logo após a criação. Se o erro indicar que o recurso foi criado mas o `PATCH`
falhou, o recurso existe e a mensagem traz o id. Confirme que os ids são de
membros do projeto e atualize o recurso com `*_update` (usando o `version`
atual) enviando `watchers`.

## Logs

Logs são enviados para stderr, não para stdout. Ajuste `TAIGA_LOG_LEVEL` para
investigar problemas sem corromper o fluxo JSON-RPC do transporte stdio.
