# Instalação detalhada

Similaridade de Identidade (México) é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_similaridade_mx`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_similaridade_mx` | OAuth 2.1 ou agent-auth |
| Cursor | `https://api.mcp.ai/p_similaridade_mx` | OAuth 2.1 ou agent-auth |
| VS Code (Copilot) | `https://api.mcp.ai/p_similaridade_mx` | OAuth 2.1 ou agent-auth |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.similaridade_mx` (ou `servers.similaridade_mx` no VS Code) do config do cliente e reinicie.
