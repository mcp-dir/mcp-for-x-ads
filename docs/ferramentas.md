# Ferramentas

MCP for X ads expõe 8 ferramentas.

### 1. `x_ads_list_accounts`
**Input**: `account` (opcional)

List the X (Twitter) ad accounts connected to this MCP: id, name, time zone and approval status.

### 2. `x_ads_get_account`
**Input**: `account` (opcional)

Details of a connected X ad account: name, time zone, approval status, business and industry.

### 3. `x_ads_list_campaigns`
**Input**: `campaign_ids` (opcional), `page_size` (opcional), `cursor` (opcional), `account` (opcional)

List campaigns of the X ad account: id, name, status, servable, currency, daily and total budget (in the currency, *_budget_amount fields) and schedule.

### 4. `x_ads_list_line_items`
**Input**: `campaign_ids` (opcional), `line_item_ids` (opcional), `page_size` (opcional), `cursor` (opcional), `account` (opcional)

List line items (ad groups) of the X ad account: id, name, campaign, status, objective, placements, bid and schedule.

### 5. `x_ads_list_promoted_posts`
**Input**: `line_item_ids` (opcional), `page_size` (opcional), `cursor` (opcional), `account` (opcional)

List promoted posts (the ads) of the X ad account: id, line item, post id, status and approval.

### 6. `x_ads_get_report`
**Input**: `level` (opcional), `ids` (opcional), `start_date` (opcional), `end_date` (opcional), `by_day` (opcional), `metric_groups` (opcional), `placement` (opcional), `account` (opcional)

Performance report (X Ads synchronous stats) by account, campaign, line item or promoted post: impressions, engagements, clicks, URL clicks, likes, reposts, replies, follows and billed spend (billed_charge, in the acc…

### 7. `x_ads_update_status`
**Input**: `level`, `ids`, `status`, `account` (opcional)

Turn X campaigns or line items ON (ACTIVE, starts spending) or OFF (PAUSED).

### 8. `x_ads_update_budget`
**Input**: `items`, `account` (opcional)

Change the daily and/or total budget of X campaigns, in the campaign currency.

## Prompts de exemplo

```
Quanto gastei no X Ads na última semana e qual campanha teve mais engajamento por real?
Quais posts promovidos do X tiveram mais cliques no link este mês?
Pause as campanhas do X que gastaram e não tiveram cliques ontem
```
