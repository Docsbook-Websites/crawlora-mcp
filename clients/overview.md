---
title: Connect Your MCP Client to Crawlora
description: Setup instructions for Claude Code, Claude Desktop, Cursor, Codex CLI, VS Code, Windsurf, Gemini CLI, and Cline/Roo Code.
---

# Connect your client

Crawlora MCP works with any MCP-capable client. Every client below points at the same hosted endpoint (`https://mcp.crawlora.net/mcp`, Streamable HTTP) and authenticates with your `CRAWLORA_API_KEY`. Keep the key in an environment variable rather than pasting it literally, and never commit it.

## Claude Code (CLI)

```bash
claude mcp add --transport http crawlora https://mcp.crawlora.net/mcp \
  --header "Authorization: Bearer ${CRAWLORA_API_KEY}"
```

Adds at `local` scope by default. Use `--scope user` for every project, or `--scope project` for a shared `.mcp.json`. Confirm with `claude mcp list`.

## Claude Desktop

Settings -> Developer -> Edit Config, then add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "crawlora": {
      "url": "https://mcp.crawlora.net/mcp",
      "transport": "streamable-http",
      "headers": { "Authorization": "Bearer YOUR_CRAWLORA_API_KEY" }
    }
  }
}
```

## Cursor

Project-local `.cursor/mcp.json` (or `~/.cursor/mcp.json` for all projects):

```json
{
  "mcpServers": {
    "crawlora": {
      "url": "https://mcp.crawlora.net/mcp",
      "headers": { "Authorization": "Bearer ${CRAWLORA_API_KEY}" }
    }
  }
}
```

## Codex CLI

```bash
codex mcp add crawlora \
  --url https://mcp.crawlora.net/mcp \
  --bearer-token-env-var CRAWLORA_API_KEY
```

## VS Code (GitHub Copilot)

`.vscode/mcp.json` (project) or your user `mcp.json`:

```json
{
  "servers": {
    "crawlora": {
      "type": "http",
      "url": "https://mcp.crawlora.net/mcp",
      "headers": { "Authorization": "Bearer ${env:CRAWLORA_API_KEY}" }
    }
  }
}
```

## Windsurf

`~/.codeium/windsurf/mcp_config.json` (note the `serverUrl` key):

```json
{
  "mcpServers": {
    "crawlora": {
      "serverUrl": "https://mcp.crawlora.net/mcp",
      "headers": { "Authorization": "Bearer ${env:CRAWLORA_API_KEY}" }
    }
  }
}
```

## Gemini CLI

`~/.gemini/settings.json` (note the `httpUrl` key):

```json
{
  "mcpServers": {
    "crawlora": {
      "httpUrl": "https://mcp.crawlora.net/mcp",
      "headers": { "Authorization": "Bearer YOUR_CRAWLORA_API_KEY" }
    }
  }
}
```

## Cline / Roo Code

Add to `cline_mcp_settings.json` using the generic remote shape:

```json
{
  "mcpServers": {
    "crawlora": {
      "url": "https://mcp.crawlora.net/mcp",
      "transport": "streamable-http",
      "headers": { "Authorization": "Bearer ${CRAWLORA_API_KEY}" }
    }
  }
}
```

## Other clients

Any client that speaks Streamable HTTP can use the generic config in `examples/mcp.json` in the repo. stdio-only clients (e.g. Zed) should run the [local server](../self-hosting.md) instead and point at its `npx` command.

## Related

- [Run the server locally](../self-hosting.md)
- [Connection reference](../connection-reference.md)
