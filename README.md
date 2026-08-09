---
title: Crawlora MCP - Hosted MCP Server for Structured Web Data
description: Connect AI clients to 893 structured public-web-data tools across 81 platforms through one hosted MCP endpoint, or run the open-source local server yourself.
---

# Crawlora MCP

**Crawlora MCP** is a hosted Model Context Protocol server that gives AI clients and agents **893 structured public-web-data tools** across 81 platform groups: search, maps, e-commerce, social, finance, travel, app stores, media, and reviews. Every tool returns clean, normalized JSON instead of HTML to parse.

Two ways to use it: connect any MCP client to the **hosted endpoint** (`https://mcp.crawlora.net/mcp`), or run the small **open-source local server** shipped in this repo (`npx` / Docker, stdio). Both expose the same 893 tools and authenticate with your Crawlora API key.

Start free with 2,000 credits/month, no card required, at [crawlora.net](https://crawlora.net).

## Where to start

- **[Connect a client](clients/overview.md)** - setup for Claude Code, Claude Desktop, Cursor, Codex CLI, VS Code, Windsurf, Gemini CLI, and Cline/Roo Code.
- **[Run the server locally](self-hosting.md)** - the open-source stdio server in this repo, if you'd rather not use the hosted endpoint.
- **[Tool catalog](tools-overview.md)** - what the 893 tools cover, by category.
- **[Connection reference](connection-reference.md)** - endpoint, auth header, and the machine-readable server card.

## Connection at a glance

| | |
|---|---|
| **Endpoint** | `https://mcp.crawlora.net/mcp` |
| **Transport** | Streamable HTTP |
| **Auth** | `Authorization: Bearer <CRAWLORA_API_KEY>` (preferred) or `x-api-key: <key>` |
| **Get a key** | [crawlora.net](https://crawlora.net) - free 2,000 credits/month |

A missing or invalid API key returns `401`.
