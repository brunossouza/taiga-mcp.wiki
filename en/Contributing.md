# Contributing

## Branch workflow

- `feature/*` branches start from `develop` and enter `develop` through squash.
- `release/*` and `hotfix/*` follow the workflow in
  [`CONTRIBUTING.md`](https://github.com/brunossouza/taiga-mcp/blob/master/CONTRIBUTING.md).
- Do not commit directly to `master` or `develop`.
- When releasing a version, update the project `CHANGELOG.md` and this wiki's
  [Changelog](Changelog.md) page in Portuguese and English.

## Local quality checks

Before opening a PR:

```bash
cargo fmt --all --check
cargo clippy --all-targets -- -D warnings
cargo test --all-targets
```

## Contract changes

Tool names, descriptions, schemas, and annotations are public API. When changing
this contract intentionally, update snapshots and documentation:

```bash
UPDATE_SNAPSHOTS=1 cargo test --test schema
UPDATE_DOCS=1 cargo test --test docs
```

Read [`docs/STABILITY.md`](https://github.com/brunossouza/taiga-mcp/blob/master/docs/STABILITY.md)
before modifying a tool.

## Commits

Use Conventional Commits in English, for example:

```text
docs: publish wiki
```
