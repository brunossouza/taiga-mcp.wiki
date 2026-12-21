# Guia de tools

O servidor expõe 189 tools em `TAIGA_TOOLSET=full` e 69 no conjunto `core`.
A referência completa de nomes, descrições e schemas está em
[`docs/tools.md`](https://github.com/brunossouza/taiga-mcp/blob/master/docs/tools.md)
e deve ser considerada a fonte de verdade.

## Convenções importantes

### Atualizações

Updates exigem o campo `version` atual. Primeiro consulte o recurso, use a versão
retornada e repita a operação após um conflito `409`.

### Paginação

As tools de listagem paginada aceitam `page`, `page_size` e `all`. Listagens paginadas usam:

```json
{"data": [], "pagination": {}}
```

Com `all=true`, a resposta pode ser um array JSON puro.

### Filtros

Use campos tipados quando disponíveis e `filters` para filtros adicionais do Taiga,
por exemplo `{"status__is_closed": false, "assigned_to": 12}`.

### Taxonomias

As tools `statuses_*` usam o campo `resource` para escolher a taxonomia:
`user_story_status`, `task_status`, `issue_status`, `epic_status`
(`/epic-statuses`), `issue_type`, `priority`, `severity` e `points` (que exige
`value` na criação). O reordenamento em lote usa o campo específico de cada
recurso, por exemplo `bulk_epic_statuses`.

### Custom Fields

User stories e tasks podem ter Custom Fields. Consulte as definições com
`custom_attributes_list(entity="userstory"|"task", project=<project_id>)` e os
valores atuais com `custom_attributes_values_get(entity=..., id=<id>)`.
Atualize com `custom_attributes_values_update` usando o `version` atual
retornado por `values_get` e `attributes_values` com os IDs dos atributos como
chaves string, preservando os valores existentes que não devem mudar.

### Watchers na criação

`watchers` informado em `epics_create`, `userstories_create`, `tasks_create`,
`issues_create`, `milestones_create` e `wiki_create` é aplicado automaticamente
por um `PATCH` após o `POST`, pois o Taiga ignora esse campo na criação. Se o
`PATCH` falhar, o recurso já foi criado e a mensagem de erro informa o id.

### Escritas e exclusões

`TAIGA_READ_ONLY=true` bloqueia escritas. Exclusões exigem
`TAIGA_ENABLE_DESTRUCTIVE=true`.

### Anexos

Envie anexos por `file_path` (arquivo regular em `TAIGA_ALLOWED_UPLOAD_DIRS`),
ou por `content_base64` com `filename`. Symlinks, diretórios e FIFOs são
rejeitados.

### Nomes legados

As tools são anunciadas e chamadas pelos nomes canônicos sem `taiga_`. Nomes
antigos como `taiga_projects_list` não são aceitos em `tools/call`; use
`projects_list`. Em `TAIGA_DISABLED_TOOLS`, use igualmente nomes sem prefixo:
uma configuração com nomes legados é rejeitada na inicialização.

## Domínios

As tools cobrem projetos, user stories, tasks, issues, epics, milestones, wiki,
memberships, roles, usuários, taxonomias, custom attributes, busca, timeline,
histórico, webhooks, export/import e anexos.
