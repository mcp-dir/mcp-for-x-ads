# Instalação detalhada

MCP for X ads é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_x_ads`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_x_ads` | OAuth 2.1 ou agent-auth |
| Cursor | `https://api.mcp.ai/p_x_ads` | OAuth 2.1 ou agent-auth |
| VS Code (Copilot) | `https://api.mcp.ai/p_x_ads` | OAuth 2.1 ou agent-auth |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

> ⏳ **Lista de espera:** o acesso está abrindo aos poucos. Entre na lista em [mcp.ai/x_ads](https://mcp.ai/x_ads); os passos abaixo funcionam quando a sua conta for liberada.

Remova o bloco `mcpServers.x_ads` (ou `servers.x_ads` no VS Code) do config do cliente e reinicie.
