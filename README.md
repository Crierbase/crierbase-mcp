<p align="center"><img src="assets/logo-512.png" width="96" alt="Crierbase"></p>

# Crierbase MCP server

Give your AI agent US public bids and bidder data. [Crierbase](https://crierbase.com/?utm_source=github&utm_medium=directory) crawls state bid registries, county, city, school district and special-district portals and SAM.gov every few hours, reads the bid documents, and records who bid on public jobs, for how much, and who won.

- **Server URL:** `https://api.crierbase.com/mcp` (Streamable HTTP, remote, nothing to install)
- **Auth:** OAuth sign-in (most clients need only the URL), or an API key in `X-API-Key: crb_...`
- **Cost:** bid search and alerts are free. Bidder data is billed per record, and every new account gets $5 of credit with no card.
- **Coverage:** a growing list of US states. The live list is at [`/v1/geo/states`](https://api.crierbase.com/v1/geo/states).

Every bid links to the issuing agency's own notice. Everything comes from public records.

## Connect

Sign up first at [crierbase.com/sign-up](https://crierbase.com/sign-up?redirect_url=%2Fapp%2Fmcp&utm_source=github&utm_medium=directory). It's free and takes about a minute.

**Claude (claude.ai, Desktop):** Settings → Connectors → Add custom connector, paste `https://api.crierbase.com/mcp`, then sign in.

**Claude Code:**

```bash
claude mcp add --transport http crierbase https://api.crierbase.com/mcp
# then run /mcp in Claude Code to sign in
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "crierbase": { "url": "https://api.crierbase.com/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "crierbase": { "type": "http", "url": "https://api.crierbase.com/mcp" }
  }
}
```

**With an API key** (scripts, clients without OAuth): create a key at [crierbase.com/app/api](https://crierbase.com/app/api) and send it as a header:

```bash
claude mcp add --transport http crierbase https://api.crierbase.com/mcp \
  --header "X-API-Key: crb_..."
```

## Tools

Bid search and alerts (free, up to 10,000 calls a month per organization):

| Tool                  | What it does                                                                                                                                       |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `search_bids`         | Open public bids by keywords, trade, county, state, notice type, value and due date                                                                |
| `get_bid`             | One bid with every extracted field (bonds, pre-bid meeting, license, quantities), evidence quotes, source listings, attachments and change history |
| `list_trades`         | The trade taxonomy with open bid counts                                                                                                            |
| `list_agencies`       | Agencies with bids, most open bids first                                                                                                           |
| `coverage`            | The portals Crierbase crawls and when each was last read                                                                                           |
| `list_subscriptions`  | Your email bid alerts                                                                                                                              |
| `create_subscription` | A new email bid alert: matching open bids are emailed right away, then new ones as they post                                                       |

Bidder data (billed per record from your balance; misses are free, and so is reading a record again within 30 days):

| Tool               | What it does                                                                                    |
| ------------------ | ----------------------------------------------------------------------------------------------- |
| `lookup_company`   | Company by domain, email or name (10¢ a profile)                                                |
| `get_company`      | Company record by id (10¢)                                                                      |
| `search_companies` | Companies by state, county, trade, stage, size and date (3¢ each)                               |
| `get_job`          | Full job record with every bidder (25¢)                                                         |
| `search_jobs`      | Jobs by place, trade, status, company, size and dates (3¢ each)                                 |
| `list_events`      | Company events (low bidder, award, new county...) since a cursor (2–25¢ each; empty polls free) |

Watches (free to create; each delivered event is billed at its event price):

| Tool           | What it does                                                                                      |
| -------------- | ------------------------------------------------------------------------------------------------- |
| `list_watches` | Your data watches and their status                                                                |
| `create_watch` | A standing search for company events in a region or for a list of companies, delivered by webhook |

All tools only read, except `create_subscription` and `create_watch`, which add an alert or a watch. No tool deletes anything.

## Try asking

- "Find roofing bids in Florida due in the next three weeks."
- "Read bid 12345 and list the bonds, the pre-bid meeting and the license I need."
- "Email me new HVAC service contracts from North Carolina school districts."
- "Who usually wins paving jobs in Cobb County, and at what price?"
- "Look up acme-paving.com: recent bids, wins, win rate and sureties."

## Links

- Bidder data API and pricing: [crierbase.com/data-api](https://crierbase.com/data-api?utm_source=github&utm_medium=directory)
- REST API docs: [crierbase.com/data-api/docs](https://crierbase.com/data-api/docs?utm_source=github&utm_medium=directory) · OpenAPI: [`/v1/openapi.json`](https://api.crierbase.com/v1/openapi.json)
- For AI agents: [crierbase.com/llms.txt](https://crierbase.com/llms.txt)
- Server card: [`/.well-known/mcp/server-card.json`](https://api.crierbase.com/.well-known/mcp/server-card.json)
- Support: support@crierbase.com

This repository holds the registry metadata and examples. The server itself is hosted by Crierbase.
