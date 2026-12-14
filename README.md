# Webflow MCP

Connect ADI agents and assistants to [Webflow](https://developers.webflow.com/data/docs/ai-tools) through Webflow's official remote Model Context Protocol (MCP) server. Inspect sites and pages, manage CMS collections and items, update SEO metadata, and publish updates.

| kind | name | what it is |
| --- | --- | --- |
| mcp | `webflow` | Webflow's official Streamable HTTP MCP server (`https://mcp.webflow.com/mcp`) |

## What it does

- **Sites & pages** — Inspect site structure, pages, and SEO metadata.
- **CMS collections** — Read schemas and create, edit, or publish CMS items.
- **Publishing** — Push approved content updates to staging or production domains.

## Install it

```sh
adi-mono marketplace install adi/webflow
```

This registers the `webflow` MCP server definition (`https://mcp.webflow.com/mcp`, Streamable HTTP transport) in your ADI MCP store.

Attach it to any ADI agent in **Settings → Agents** or via CLI:

```sh
adi-mono agents save <your-agent> --mcp webflow
```

Verify the server definition:

```sh
adi-mono mcp show webflow
```

## Authentication

- **Transport**: Streamable HTTP (`https://mcp.webflow.com/mcp`)
- **Auth**: OAuth 2.1 — sign in with your Webflow account and choose the sites to authorize.

## Verify

Once connected and authenticated, try asking your agent:

> "List my Webflow sites and their CMS collections."

## Links

- Official MCP documentation: https://developers.webflow.com/data/docs/ai-tools
