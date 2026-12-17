# MCP for X ads

### As suas contas de anúncio do X dentro do Claude, ChatGPT e agentes de IA, com prévia e confirmação em toda mudança (lista de espera)

> ⚠️ Conector independente da MCP.AI, sem afiliação, patrocínio nem endosso do X. X é marca de X Corp., citada só para identificar a plataforma de anúncios.

Traga as suas contas de anúncio do X (antigo Twitter) para o Claude, ChatGPT, Cursor ou o seu agente pela X Ads API oficial, entrando com o login do próprio X (sem senha na mcp.ai). O agente lê campanhas, grupos e posts promovidos, traz impressões, engajamentos, cliques, cliques no link, curtidas, reposts, respostas, seguidores e gasto de qualquer período, pausa ou ativa campanhas e grupos e muda o orçamento diário ou total. Toda mudança mostra uma prévia e só roda depois da sua confirmação. **O acesso abre por lista de espera** em [mcp.ai/x_ads](https://mcp.ai/x_ads) enquanto testamos com as primeiras contas de anúncio.

- 📊 **Relatórios**: impressões, engajamentos, cliques, cliques no link, curtidas, reposts, respostas, seguidores e gasto, por conta, campanha, grupo ou post promovido, em qualquer período
- 🧭 **Estrutura da conta**: campanhas, grupos (line items) e posts promovidos com orçamento, lance, posicionamento, status e aprovação
- ⏯️ **Pausar/ativar**: campanhas ou grupos, com prévia e confirmação
- 💰 **Orçamento**: diário ou total, na moeda da conta, com atual × novo antes de confirmar
- 🏢 **Várias contas**: um login do X libera todas as contas a que você tem acesso (agências)
- 🌐 **API REST espelhada** para o seu backend, além do MCP

[English version](README.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

> ⏳ **Lista de espera:** o acesso está abrindo aos poucos. Entre na lista em [mcp.ai/x_ads](https://mcp.ai/x_ads); os passos abaixo funcionam quando a sua conta for liberada.

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `MCP for X ads` e **URL** `https://api.mcp.ai/p_x_ads`.

### Cursor

[➕ Instalar MCP for X ads no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=x_ads&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF94X2FkcyJ9)

### VS Code (Copilot Chat)

[➕ Instalar MCP for X ads no VS Code](vscode:mcp/install?name=x_ads&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_x_ads%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_x_ads
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Quanto gastei no X Ads na última semana e qual campanha teve mais engajamento por real?
Quais posts promovidos do X tiveram mais cliques no link este mês?
Pause as campanhas do X que gastaram e não tiveram cliques ontem
```

---

## 8 ferramentas disponíveis

| Tool | Descrição |
|---|---|
| `x_ads_list_accounts` | List the X (Twitter) ad accounts connected to this MCP: id, name, time zone and approval status. |
| `x_ads_get_account` | Details of a connected X ad account: name, time zone, approval status, business and industry. |
| `x_ads_list_campaigns` | List campaigns of the X ad account: id, name, status, servable, currency, daily and total budget (in the currency, *_budget_amount fields) and schedule. |
| `x_ads_list_line_items` | List line items (ad groups) of the X ad account: id, name, campaign, status, objective, placements, bid and schedule. |
| `x_ads_list_promoted_posts` | List promoted posts (the ads) of the X ad account: id, line item, post id, status and approval. |
| `x_ads_get_report` | Performance report (X Ads synchronous stats) by account, campaign, line item or promoted post: impressions, engagements, clicks, URL clicks, likes, reposts, replies, follows and billed spend (billed_charge, in the acc… |
| `x_ads_update_status` | Turn X campaigns or line items ON (ACTIVE, starts spending) or OFF (PAUSED). |
| `x_ads_update_budget` | Change the daily and/or total budget of X campaigns, in the campaign currency. |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Cobrança por conexão ativa. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**É um produto do X?**
Não. É um conector independente da MCP.AI que usa a API oficial de anúncios do X, com o login do próprio X. X é marca de X Corp., citada só para identificar a plataforma, sem afiliação, patrocínio nem endosso.

**Já está disponível?**
Está em lista de espera enquanto testamos com as primeiras contas. Entre na lista em mcp.ai/x_ads e avisamos quando abrir para você.

**Cria campanhas ou anúncios?**
Não. Lê campanhas, grupos, posts promovidos e relatórios, pausa ou ativa e muda orçamento. Criar campanha e anúncio continua no X Ads. Nunca publica no seu perfil.

**Quanto custa?**
Grátis por 10 chamadas ou 24 horas. Depois, R$ 29,90 por conta de anúncio conectada por mês (US$ 5,90 fora do Brasil). O gasto com anúncios continua sendo cobrado pelo X.

**A IA pode mexer no meu orçamento sozinha?**
Não. Antes de pausar, ativar ou mudar orçamento, o agente mostra o que vai mudar (valor antigo e novo) e só aplica com a sua confirmação.

**O servidor é open source?**
O servidor é proprietário (hospedado). Este repositório é o wrapper público com manifestos, docs e skills, tudo MIT.


---

## Suporte

- 📧 [x_ads@mcp.ai](mailto:x_ads@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-x-ads/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_x_ads` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
