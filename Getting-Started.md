# Primeiros passos

## Requisitos

- Rust 1.88 ou superior para compilação local.
- Uma instância Taiga acessível.
- Credenciais de usuário/senha ou um token da API.

## Instalação com mise

```bash
mise use -g github:brunossouza/taiga-mcp
taiga-mcp --version
```

Para fixar uma versão, acrescente a tag desejada ao identificador do release,
por exemplo `github:brunossouza/taiga-mcp@<versão>`.

## Instalação com Cargo

```bash
cargo install --git https://github.com/brunossouza/taiga-mcp
```

## Configuração mínima

Defina `TAIGA_URL`, `TAIGA_USERNAME` e `TAIGA_PASSWORD`, ou use `TAIGA_API_TOKEN`.
Consulte [Configuração](Configuration.md) para todas as opções.

## Execução

O transporte padrão é stdio:

```bash
taiga-mcp
```

Exemplo de configuração de cliente MCP:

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
