# Similaridade de Identidade (México)

### Similaridade de Identidade (México) for Claude, ChatGPT and AI agents

Compares the provided data of a person in Mexico (CURP, name, birth, address) and returns the similarity score against the record. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `Similaridade de Identidade (México)`, URL `https://api.mcp.ai/p_similaridade_mx`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=similaridade_mx&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9zaW1pbGFyaWRhZGVfbXgifQ==)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=similaridade_mx&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_similaridade_mx%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_similaridade_mx
```

---

## 1 tool

| Tool | Description |
|---|---|
| `similaridade_mx_consultar` | Compara os dados informados de uma pessoa no México (CURP, nome, nascimento, endereço) e retorna o grau de similaridade com o cadastro. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_similaridade_mx` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
