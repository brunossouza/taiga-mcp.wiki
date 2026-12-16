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

## Instalação da skill

Instale a skill `taiga` (fluxos `criar`, `puxar` e `concluir`) no seu agente:

```bash
npx skills add brunossouza/taiga-mcp --skill taiga
```

A skill fica em `skills/taiga/SKILL.md` e pressupõe o servidor `taiga-mcp`
configurado no cliente MCP.

## Configuração mínima

Defina `TAIGA_URL` e, além dela, `TAIGA_USERNAME` + `TAIGA_PASSWORD` ou
`TAIGA_API_TOKEN`. Consulte [Configuração](Configuration) para todas as opções.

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
