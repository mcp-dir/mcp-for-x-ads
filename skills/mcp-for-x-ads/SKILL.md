---
name: mcp-for-x-ads
description: Manage the user's own X (Twitter) ad accounts (X Ads API): performance reports for any period (x_ads_get_report), accounts/campaigns/ad groups/promoted posts (x_ads_list_*, x_ads_get_account), pause/activate (x_ads_update_status) and budgets (x_ads_update_budget). Writes need the user's explicit confirmation: show the preview (old vs new) and apply only after they agree. Amounts are in the account currency. Remote server at https://api.mcp.ai/p_x_ads (access opens through the waitlist at mcp.ai/x_ads).
---

# MCP for X ads — REST API skill

Você tem acesso à **MCP for X ads** REST API na MCP.AI.

> Traga as suas contas de anúncio do X (antigo Twitter) para o Claude, ChatGPT, Cursor ou o seu agente pela X Ads API oficial, entrando com o login do próprio X (sem senha na mcp.ai). O agente lê campanhas, grupos e posts promovidos, traz impressões, engajamentos, cliques, cliques no link, curtidas, reposts, respostas, seguidores e gasto de qualquer período, pausa ou ativa campanhas e grupos e muda o orçamento diário ou total. Toda mudança mostra uma prévia e só roda depois da sua confirmação. **O acesso abre por lista de espera** em [mcp.ai/x_ads](https://mcp.ai/x_ads) enquanto testamos com as primeiras contas de anúncio.

## Base URL

```
https://api.mcp.ai/api/x_ads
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
curl -X POST https://api.mcp.ai/api/x_ads/get/account \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/x_ads/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (8)

#### `x_ads_get_account`

Dados da conta: fuso, aprovação e empresa. _(POST /api/x_ads/get/account)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Which connected X ad account (id or name) when there is more than one. See x_ads_list_accounts. |

#### `x_ads_get_report`

Relatório por conta, campanha, grupo ou anúncio: impressões, engajamentos, cliques, curtidas, reposts, seguidores e gasto, por período. _(POST /api/x_ads/get/report)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `level` | string | Não | account, campaign (default), line_item or promoted_post. (account, campaign, line_item, promoted_post) |
| `ids` | string[] | Não | Ids at that level. Default: the level's items (up to 100). |
| `start_date` | string | Não | YYYY-MM-DD. Default: 7 days ago. |
| `end_date` | string | Não | YYYY-MM-DD, inclusive. Default: yesterday. |
| `by_day` | boolean | Não |  |
| `metric_groups` | string[] | Não |  (ENGAGEMENT, BILLING, VIDEO, MEDIA, WEB_CONVERSION, MOBILE_CONVERSION, LIFE_TIME_VALUE_MOBILE_CONVERSION) |
| `placement` | string | Não |  (ALL_ON_TWITTER, PUBLISHER_NETWORK) |
| `account` | string | Não | Which connected X ad account (id or name) when there is more than one. See x_ads_list_accounts. |

#### `x_ads_list_accounts`

Contas de anúncio do X conectadas (id, nome, fuso). _(POST /api/x_ads/list/accounts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Which connected X ad account (id or name) when there is more than one. See x_ads_list_accounts. |

#### `x_ads_list_campaigns`

Campanhas com status, moeda, orçamento diário e total e período. _(POST /api/x_ads/list/campaigns)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `campaign_ids` | string[] | Não |  |
| `page_size` | integer | Não | Items per page (default 200). |
| `cursor` | string | Não | next_cursor from the previous call. |
| `account` | string | Não | Which connected X ad account (id or name) when there is more than one. See x_ads_list_accounts. |

#### `x_ads_list_line_items`

Grupos de anúncios (line items) com objetivo, posicionamento, lance e status. _(POST /api/x_ads/list/line/items)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `campaign_ids` | string[] | Não |  |
| `line_item_ids` | string[] | Não |  |
| `page_size` | integer | Não | Items per page (default 200). |
| `cursor` | string | Não | next_cursor from the previous call. |
| `account` | string | Não | Which connected X ad account (id or name) when there is more than one. See x_ads_list_accounts. |

#### `x_ads_list_promoted_posts`

Posts promovidos (os anúncios) com status e aprovação. _(POST /api/x_ads/list/promoted/posts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `line_item_ids` | string[] | Não |  |
| `page_size` | integer | Não | Items per page (default 200). |
| `cursor` | string | Não | next_cursor from the previous call. |
| `account` | string | Não | Which connected X ad account (id or name) when there is more than one. See x_ads_list_accounts. |

#### `x_ads_update_budget`

Muda o orçamento diário ou total de campanhas, mostrando o valor antigo e o novo e esperando a sua confirmação. _(POST /api/x_ads/update/budget)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `items` | object[] | Sim |  |
| `account` | string | Não | Which connected X ad account (id or name) when there is more than one. See x_ads_list_accounts. |

#### `x_ads_update_status`

Ativa ou pausa campanhas ou grupos, depois que você confirma. _(POST /api/x_ads/update/status)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `level` | string | Sim |  (campaign, line_item) |
| `ids` | string[] | Sim |  |
| `status` | string | Sim |  (ACTIVE, PAUSED) |
| `account` | string | Não | Which connected X ad account (id or name) when there is more than one. See x_ads_list_accounts. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_x_ads` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
