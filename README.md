# DealBrief MCP server

Documentation for the hosted DealBrief MCP server. The server itself is closed source.

DealBrief (https://dealbrief.co.uk) reads Companies House filings, The Gazette and HM Land Registry each day. It matches insolvency notices (administration, liquidation, receivership and winding-up petitions) to the registered land the company owns, and shows the practitioner where the notice names one. Property ownership data covers England and Wales. Scotland has no open land registry, so DealBrief covers the mortgaged subset of Scottish company holdings only. Distress signals are indicators, not facts, and DealBrief is not financial, investment or legal advice.

The MCP server lets Claude, ChatGPT or any MCP client query that data from your own DealBrief account.

## Endpoint

```
https://api.dealbrief.co.uk/mcp
```

Transport: streamable HTTP. The server is read-only. Every call is scoped to the signed-in user or the owner of the API key, so your watchlist and briefings are yours alone.

## Authentication

### Sign in (Claude, ChatGPT)

Add `https://api.dealbrief.co.uk/mcp` as a custom connector, choose OAuth, and sign in with your DealBrief email and password when prompted. DealBrief supports OAuth 2.1 with PKCE and dynamic client registration, and publishes protocol metadata at `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server`. Step-by-step guides and example questions: https://dealbrief.co.uk/mcp

### API key

For scripts and clients without OAuth, send a personal API key as a Bearer token:

```
Authorization: Bearer dbk_...
```

Create the key in the DealBrief app (https://app.dealbrief.co.uk) under Settings, then Connect your AI. The key is shown once when you create it. You can revoke it there at any time, and a revoked key is rejected on its next call.

## Plans

MCP access needs an active paid plan: Sourcer, Pro, Team or Fund. It is not available during the 14-day trial or on the Leads plan. You can create a key during the trial, but tool calls return an error until your subscription is active. See https://dealbrief.co.uk/pricing for current prices (ex VAT).

## Tools

The server has ten tools, all read-only. Two older tool names still work as deprecated aliases (see below).

| Tool | What it does |
|---|---|
| `search_properties` | Searches England and Wales company-owned properties, ranked by owner stress score. Filter by area (council code or drawn polygon), tenure, ownership, receiver appointed, winding-up petition, EPC exposure, equity band and more. |
| `owner_portfolio` | Lists every HM Land Registry title held by one owner, by Companies House number (or owner name, approximate). |
| `recent_insolvency_feed` | Lists newly published Gazette insolvency notices over a lookback window, optionally only for companies that own property. |
| `watchlist_status` | Shows the properties on your watchlist with each owner's current distress flags and latest Gazette notice. |
| `property_detail` | Returns one title in full: ownership, last sale, tenure, planning context, EPC, indicative valuation, flood risk and the owner's distress record. |
| `valuation_estimate` | Gives an indicative desktop valuation range for a postcode from HM Land Registry sold prices. It is not a RICS valuation. |
| `tired_landlord_leads` | Lists private-rented homes whose latest EPC is band E, F or G, a signal of landlords facing the 2030 energy efficiency deadline. |
| `owner_event_score_explain` | Explains a company's 0 to 100 stress score: the signals, the reasoning and when it was last refreshed. |
| `scottish_owner_event_leads` | Ranks Scottish companies holding property under a live standard security (mortgaged subset only). |
| `briefings_latest` | Returns your most recent DealBrief morning briefings with ranked opportunities and the reasoning behind each. |

### Deprecated aliases

Two tools were renamed. The old names still work, take the same arguments and return the same results, but new setups should use the new names.

| Old name (deprecated) | Use instead |
|---|---|
| `distress_score_explain` | `owner_event_score_explain` |
| `scottish_distress_leads` | `scottish_owner_event_leads` |

## Setup

### Claude Code

```bash
claude mcp add --transport http dealbrief https://api.dealbrief.co.uk/mcp \
  --header "Authorization: Bearer dbk_..."
```

### Claude Desktop

Settings, Developer, Edit Config. Add this to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "dealbrief": {
      "url": "https://api.dealbrief.co.uk/mcp",
      "headers": { "Authorization": "Bearer dbk_..." }
    }
  }
}
```

Replace `dbk_...` with your key.

### Any other MCP client

Point the client at `https://api.dealbrief.co.uk/mcp` using streamable HTTP, with the header `Authorization: Bearer <your key>`.

## Example prompts

- "Which owners on my watchlist had a receiver appointed this week?"
- "Show me everything this company owns, then explain why its distress score is what it is."
- "Any new insolvency notices in the last 14 days on companies that own property?"

## Data sources

Official open data from HM Land Registry, Companies House, The Gazette and Ordnance Survey, plus EPC data for the energy rating tools. Results link back to the underlying record where one exists.

## Limits

- England and Wales land ownership. Scotland is the mortgaged subset only.
- Distress signals are indicators, not facts. Check the source filing before acting.
- Valuations are indicative and not a RICS valuation.
- Each user can hold up to 10 active API keys.
- Rate limits: 120 requests a minute and 5,000 a day per account, across all keys and connections.
- OAuth access tokens last 30 minutes and refresh automatically. Sign-in uses email and password; Google-only accounts set a password first.

## Support

hello@dealbrief.co.uk

- Website: https://dealbrief.co.uk
- Pricing: https://dealbrief.co.uk/pricing
