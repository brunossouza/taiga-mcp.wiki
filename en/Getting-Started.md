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

## Minimal configuration

Set `TAIGA_URL` and, in addition to it, `TAIGA_USERNAME` + `TAIGA_PASSWORD` or
`TAIGA_API_TOKEN`. See [Configuration](Configuration.md) for all options.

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
