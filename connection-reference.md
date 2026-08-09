---
title: Connection Reference - Endpoint, Auth, Server Card
description: The hosted MCP endpoint, supported transport, authentication headers, and where to find the machine-readable server card.
---

# Connection reference

| | |
|---|---|
| **Endpoint** | `https://mcp.crawlora.net/mcp` |
| **Transport** | Streamable HTTP |
| **Auth** | `Authorization: Bearer <CRAWLORA_API_KEY>` (preferred) - `x-api-key: <key>` also accepted |
| **Get a key** | [crawlora.net](https://crawlora.net) (free 2,000 credits/mo) |
| **Server card** | https://crawlora.net/.well-known/mcp/server-card.json |

A missing or invalid API key returns `401`.

## Hosted vs local

- **Hosted (recommended)** - paste the URL into your client settings, no Node.js required. See [Connect a client](clients/overview.md).
- **Local open-source server** - run `index.mjs` from this repo yourself over stdio. See [Run it locally](self-hosting.md). Useful for stdio-only clients, or if you'd rather run the server than call the hosted endpoint.

Both paths expose the same 893 tools and authenticate with the same `CRAWLORA_API_KEY`.

## Related

- [Tool catalog by category](tools-overview.md)
- [Back to overview](README.md)
