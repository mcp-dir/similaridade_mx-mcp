---
name: similaridade_mx-mcp
description: Skill da REST API do Similaridade de Identidade (México) na MCP.AI: 1 endpoint em /api/similaridade_mx. Compara os dados informados de uma pessoa no México (CURP, nome, nascimento, endereço) e retorna o grau de similaridade com o cadastro. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Similaridade de Identidade (México) — REST API skill

Você tem acesso à **Similaridade de Identidade (México)** REST API na MCP.AI.

> Compara os dados informados de uma pessoa no México (CURP, nome, nascimento, endereço) e retorna o grau de similaridade com o cadastro. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/similaridade_mx
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/similaridade_mx/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"CURP":"...","Name":"...","Surname":"...","DOB":"...","Address":"...","City":"...","State":"...","PostCode":"...","Phone":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/similaridade_mx/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `similaridade_mx_consultar`

Compara os dados informados de uma pessoa no México (CURP, nome, nascimento, endereço) e retorna o grau de similaridade com o cadastro. _(POST /api/similaridade_mx/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `CURP` | string | Sim | Parâmetro de consulta "CURP". |
| `Name` | string | Sim | Parâmetro de consulta "Name". |
| `Surname` | string | Sim | Parâmetro de consulta "Surname". |
| `DOB` | string | Sim | Parâmetro de consulta "DOB". |
| `Address` | string | Sim | Parâmetro de consulta "Address". |
| `City` | string | Sim | Parâmetro de consulta "City". |
| `State` | string | Sim | Parâmetro de consulta "State". |
| `PostCode` | string | Sim | Parâmetro de consulta "PostCode". |
| `Phone` | string | Sim | Parâmetro de consulta "Phone". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_similaridade_mx` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
