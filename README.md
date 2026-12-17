# MCP for X ads (X Ads API)

### Your X ad accounts inside Claude, ChatGPT and AI agents, with preview and confirm on every change (waitlist)

> ⚠️ Independent connector by MCP.AI, not affiliated with, sponsored or endorsed by X. X is a trademark of X Corp., named only to identify the ad platform.

Bring your own X (formerly Twitter) ad accounts into Claude, ChatGPT, Cursor or your own agent through the official X Ads API, signing in with X (no password on mcp.ai). Your agent reads campaigns, ad groups and promoted posts, reports impressions, engagements, clicks, link clicks, likes, reposts, replies, follows and spend for any period, pauses or turns on campaigns and ad groups and changes daily or total budgets. Every change shows a preview and runs only after you confirm. **Access is opening through a waitlist** at [mcp.ai/x_ads](https://mcp.ai/x_ads) while we test with the first ad accounts.

- 📊 **Reports**: impressions, engagements, clicks, link clicks, likes, reposts, replies, follows and spend, by account, campaign, ad group or promoted post, for any period
- 🧭 **Account structure**: campaigns, ad groups (line items) and promoted posts with budget, bid, placement, status and approval
- ⏯️ **Pause/activate**: campaigns or ad groups, with preview and confirm
- 💰 **Budgets**: daily or total, in the account currency, with current vs new before you confirm
- 🏢 **Many ad accounts**: one X sign-in covers every account you can access (agencies)
- 🌐 **Mirrored REST API** for your backend, on top of MCP

[Versão em português](README.pt.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

> ⏳ **Waitlist:** access is opening gradually. Join at [mcp.ai/x_ads](https://mcp.ai/x_ads); the steps below work once your account is enabled.

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `MCP for X ads` and **URL** `https://api.mcp.ai/p_x_ads`.

### Cursor

[➕ Install MCP for X ads in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=x_ads&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF94X2FkcyJ9)

### VS Code (Copilot Chat)

[➕ Install MCP for X ads in VS Code](vscode:mcp/install?name=x_ads&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_x_ads%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_x_ads
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
How much did I spend on X Ads last week and which campaign had the most engagement per dollar?
Which X promoted posts got the most link clicks this month?
Pause the X campaigns that spent with no clicks yesterday
```

---

## 8 tools available

| Tool | Description |
|---|---|
| `x_ads_list_accounts` | List the X (Twitter) ad accounts connected to this MCP: id, name, time zone and approval status. |
| `x_ads_get_account` | Details of a connected X ad account: name, time zone, approval status, business and industry. |
| `x_ads_list_campaigns` | List campaigns of the X ad account: id, name, status, servable, currency, daily and total budget (in the currency, *_budget_amount fields) and schedule. |
| `x_ads_list_line_items` | List line items (ad groups) of the X ad account: id, name, campaign, status, objective, placements, bid and schedule. |
| `x_ads_list_promoted_posts` | List promoted posts (the ads) of the X ad account: id, line item, post id, status and approval. |
| `x_ads_get_report` | Performance report (X Ads synchronous stats) by account, campaign, line item or promoted post: impressions, engagements, clicks, URL clicks, likes, reposts, replies, follows and billed spend (billed_charge, in the acc… |
| `x_ads_update_status` | Turn X campaigns or line items ON (ACTIVE, starts spending) or OFF (PAUSED). |
| `x_ads_update_budget` | Change the daily and/or total budget of X campaigns, in the campaign currency. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Billed per connected account. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is this an X product?**
No. It's an independent MCP.AI connector that uses X's official advertising API, with X's own sign-in. X is a trademark of X Corp., named only to identify the platform, with no affiliation, sponsorship or endorsement.

**Is it available yet?**
It's on a waitlist while we test with the first accounts. Join it at mcp.ai/x_ads and we'll let you know when it opens for you.

**Does it create campaigns or ads?**
No. It reads campaigns, ad groups, promoted posts and reports, pauses or turns them on and changes budgets. Creating campaigns and ads stays in X Ads. It never posts on your profile.

**How much does it cost?**
Free for 10 calls or 24 hours. Then US$5.90 per connected ad account per month (R$ 29,90 in Brazil). Your ad spend is still billed by X.

**Can the AI change my budget on its own?**
No. Before pausing, turning on or changing a budget, the agent shows what will change (old and new amount) and only applies it with your confirmation.

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [x_ads@mcp.ai](mailto:x_ads@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-x-ads/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_x_ads` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
