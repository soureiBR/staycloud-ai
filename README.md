# StayCloud para assistentes de IA

> _English below._

Conecte o seu assistente de IA à sua conta StayCloud pelo servidor MCP oficial,
`https://core.staycloud.com/mcp`. Ele passa a responder perguntas como "quais faturas estão em
aberto?" ou "quando vence o domínio meusite.com.br?". Nesta versão, só leitura.

## 1. Crie um token

No Painel da StayCloud: **Conta › Segurança › Tokens de API › Novo token**. Escolha os escopos que o
assistente deve ter (`services:read`, `domains:read`, `billing:read`, `account:read`) e guarde o valor
numa variável de ambiente:

```bash
export STAYCLOUD_PAT="stay_pat_..."
```

> Use o nome `STAYCLOUD_PAT`. Alguns clientes não leem variáveis terminadas em `_TOKEN` ou `_KEY` no
> cabeçalho de servidores remotos.

## 2. Conecte o seu assistente

### Claude Code (plugin)

```text
/plugin marketplace add soureiBR/staycloud-ai
/plugin install staycloud@staycloud
```

O plugin traz o servidor MCP e uma skill que ensina o Claude a usar as ferramentas (valores em
centavos, paginação, erros de escopo).

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "staycloud": {
      "url": "https://core.staycloud.com/mcp",
      "headers": { "Authorization": "Bearer ${env:STAYCLOUD_PAT}" }
    }
  }
}
```

### Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.staycloud]
url = "https://core.staycloud.com/mcp"
bearer_token_env_var = "STAYCLOUD_PAT"
```

### VS Code

`.vscode/mcp.json` (o VS Code pede o token na primeira vez):

```json
{
  "servers": {
    "staycloud": {
      "type": "http",
      "url": "https://core.staycloud.com/mcp",
      "headers": { "Authorization": "Bearer ${input:staycloud-pat}" }
    }
  },
  "inputs": [
    { "type": "promptString", "id": "staycloud-pat", "description": "Token da API StayCloud", "password": true }
  ]
}
```

### Gemini CLI

```bash
gemini mcp add --transport http staycloud https://core.staycloud.com/mcp \
  --header "Authorization: Bearer $STAYCLOUD_PAT"
```

## Ferramentas

| Ferramenta | Escopo | O que faz |
|---|---|---|
| `account_get_token_info` | qualquer | Conta e escopos do token |
| `account_get_account` | `account:read` | Dados e cadastro da conta |
| `services_list_services`, `services_get_service` | `services:read` | Hospedagem, VPS e revenda |
| `domains_list_domains`, `domains_get_domain` | `domains:read` | Domínios |
| `billing_list_invoices`, `billing_get_invoice` | `billing:read` | Faturas |

Documentação completa da API: <https://core.staycloud.com/v1/docs>.

---

## English

Connect your AI assistant to your StayCloud account through the official MCP server at
`https://core.staycloud.com/mcp` (read-only for now).

1. In the StayCloud Panel, create an API token (**Account › Security › API tokens**) and export it:
   `export STAYCLOUD_PAT="stay_pat_..."`.
2. **Claude Code:** `/plugin marketplace add soureiBR/staycloud-ai`, then
   `/plugin install staycloud@staycloud`. For Cursor, Codex, VS Code and Gemini CLI, use the
   configurations above.

Full API reference: <https://core.staycloud.com/v1/docs>.
