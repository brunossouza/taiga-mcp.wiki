# Getting Started

## Requirements

- Rust 1.88 or newer for local builds.
- An accessible Taiga instance.
- User/password credentials or an API token.

## Install with mise

```bash
mise use -g github:brunossouza/taiga-mcp
taiga-mcp --version
```

To pin a release, append the desired tag to the release identifier, such as
`github:brunossouza/taiga-mcp@<version>`.

## Install with Cargo

```bash
cargo install --git https://github.com/brunossouza/taiga-mcp
```

## Install the skill

Install the `taiga` skill (`criar`, `puxar`, and `concluir` flows) in your agent:

```bash
npx skills add brunossouza/taiga-mcp --skill taiga
```

The skill lives at `skills/taiga/SKILL.md` and assumes the `taiga-mcp` server is
configured in the MCP client.

## Minimal configuration

Set `TAIGA_URL` and, in addition to it, `TAIGA_USERNAME` + `TAIGA_PASSWORD` or
`TAIGA_API_TOKEN`. See [Configuration](Configuration) for all options.

## Run

The default transport is stdio:

```bash
taiga-mcp
```

Example MCP client configuration:

```json
{
  "mcpServers": {
    "taiga": {
      "command": "taiga-mcp",
      "env": {
        "TAIGA_URL": "https://taiga.example.com",
        "TAIGA_USERNAME": "your-user",
        "TAIGA_PASSWORD": "your-pass"
      }
    }
  }
}
```
