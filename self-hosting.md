---
title: Run the Crawlora MCP Server Locally
description: Use the open-source stdio server shipped in this repo instead of the hosted endpoint, via npx, npm, or Docker.
---

# Run it locally (open-source server)

This repo ships a small **stdio** MCP server (`index.mjs`) that exposes the same 893 tools, each wrapping the Crawlora REST API (`https://api.crawlora.net/api/v1`) with your `CRAWLORA_API_KEY`. Use this if you'd rather run the server yourself than call the hosted endpoint.

```bash
# Node 20+ (no install)
CRAWLORA_API_KEY=your-key npx -y crawlora-mcp

# or from a clone
npm install && CRAWLORA_API_KEY=your-key node index.mjs

# or Docker
docker build -t crawlora-mcp . && docker run -i -e CRAWLORA_API_KEY=your-key crawlora-mcp
```

Client config (stdio):

```json
{
  "mcpServers": {
    "crawlora": {
      "command": "npx",
      "args": ["-y", "crawlora-mcp"],
      "env": { "CRAWLORA_API_KEY": "your-key" }
    }
  }
}
```

The tool definitions in `tools.json` are generated from Crawlora's published API catalog. Each one carries its real input schema and maps to a single REST endpoint.

## Related

- [Connect a hosted client instead](clients/overview.md)
- [Tool catalog by category](tools-overview.md)
