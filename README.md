# Kindora Foundation Discovery (MCP server)

Find funders and open grants for nonprofits, from an AI assistant. Kindora's remote MCP server
answers questions about US and international foundations, who funds whom, open grant
programs, and IRS 990 filings.

- **Endpoint:** `https://mcp.kindora.co/mcp` (streamable HTTP)
- **Sign-in:** none for the free tools. A free key gives an app or script its own allowance;
  paid workspace tools use a key from Kindora's Settings → Developers.
- **Registry entry:** `io.github.Kindora-PBC/foundation-discovery` in the
  [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.Kindora-PBC)
- **Docs and limits:** https://www.kindora.co/developers

This repository holds the server's public listing and how to connect. The server is a hosted
service; its source code is not published here.

## Connect

**Claude (claude.ai or Claude Desktop):** click Customize in the sidebar, open Connectors,
search for Kindora and click + on Kindora Funder Discovery. To add it by URL instead, use
+ Add → Add custom connector and paste `https://mcp.kindora.co/mcp`.

**Claude Code:**

```sh
claude mcp add --transport http kindora https://mcp.kindora.co/mcp
```

**Cursor** (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "kindora": { "url": "https://mcp.kindora.co/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "kindora": { "type": "http", "url": "https://mcp.kindora.co/mcp" }
  }
}
```

Any other client that connects to remote MCP servers over streamable HTTP can use the
endpoint directly.

More clients, and instructions for agents: https://www.kindora.co/mcp and
https://www.kindora.co/agents

## What it can do

| Tool | What it answers |
|---|---|
| `search_funders` | Grantmakers by name, topic or place |
| `search_open_grants` | Open grant programs and government grants by topic or cause |
| `find_funders_for_peers` | Funders that have granted to organizations like yours |
| `find_funders_of_nonprofit` | Who has funded one named nonprofit |
| `search_nonprofits` | US nonprofits by cause, place, size or funding received |
| `search_organizations` | Nonprofits, NGOs and social enterprises in the US, Canada, the UK, Australia, Kenya and more |
| `get_organization_profile` | One organization's registrations, filings, website facts and funders |
| `get_funder_profile` | One funder's profile, focus areas and how to apply |
| `get_foundation_grants` | The grants one funder has made |
| `get_funder_stats` | One funder's giving totals by cause, state and country |
| `get_990_summary` | One funder's IRS 990 history: assets, giving and payout by year |
| `search_funder_jobs` | Open jobs at foundations |
| `get_ntee_codes` | The IRS cause-code list |
| `start_kindora_profile` | Set up a nonprofit on Kindora, when the person asks |
| `start_connect_profile` | Set up a person's Kindora Connect profile, when the person asks |
| `health_check`, `list_tools` | Server status and help |

Every tool only reads public data except the two `start_` tools, which email the person a
link to confirm. The current list is always what the server returns from `tools/list`.

## Data

IRS Form 990 filings and the Business Master File, Canada's CRA charity filings,
360Giving (UK), the Charity Commission for England and Wales, OSCR, the ACNC, Kenya's NGO
board, IATI, funders' and organizations' own websites, foundation job boards, and government
grant listings.

## Support and policies

- Support: support@kindora.co
- Security reports: https://www.kindora.co/.well-known/security.txt
- Privacy: https://www.kindora.co/privacy
- Terms: https://www.kindora.co/terms

## Licence

The MIT licence in this repository covers the files in this repository only. Use of the
Kindora service and its data is governed by Kindora's [terms](https://www.kindora.co/terms).
