# Contribuição

## Fluxo de branches

- `feature/*` parte de `develop` e entra em `develop` por squash.
- `release/*` e `hotfix/*` seguem o fluxo definido em
  [`CONTRIBUTING.md`](https://github.com/brunossouza/taiga-mcp/blob/master/CONTRIBUTING.md).
- Não faça commits diretos em `master` ou `develop`.
- Ao lançar uma versão, atualize o `CHANGELOG.md` do projeto e a página
  [Changelog](Changelog.md) desta wiki em português e inglês.

## Qualidade local

Antes de abrir um PR:

```bash
cargo fmt --all --check
cargo clippy --all-targets -- -D warnings
cargo test --all-targets
```

## Alterações de contrato

Nomes, descrições, schemas e anotações das tools são contrato público. Ao alterar
intencionalmente esse contrato, atualize os snapshots e a documentação:

```bash
UPDATE_SNAPSHOTS=1 cargo test --test schema
UPDATE_DOCS=1 cargo test --test docs
```

Consulte [`docs/STABILITY.md`](https://github.com/brunossouza/taiga-mcp/blob/master/docs/STABILITY.md)
antes de modificar uma tool.

## Commits

Use Conventional Commits em inglês, por exemplo:

```text
docs: publish wiki
```
