# APIWallet MCP Server

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue.svg)](https://modelcontextprotocol.io)
[![Endpoint](https://img.shields.io/badge/endpoint-apiwallet.dev%2Fmcp-0A7.svg)](https://apiwallet.dev/mcp)
[![Docs](https://img.shields.io/badge/docs-apiwallet.dev%2Fdocs-informational.svg)](https://apiwallet.dev/docs)
[![Glama](https://img.shields.io/badge/Glama-connector-6E56CF.svg)](https://glama.ai/mcp/connectors/dev.apiwallet/apiwallet)

Listed on Glama: [connector listing](https://glama.ai/mcp/connectors/dev.apiwallet/apiwallet) · [server listing](https://glama.ai/mcp/servers/ApiWalletDev/apiwallet-mcp)

Hosted remote [Model Context Protocol](https://modelcontextprotocol.io) server for [APIWallet](https://apiwallet.dev): one prepaid wallet and one API key for live search, SEO, scraping, verification, and screenshot APIs.

| | |
| --- | --- |
| **Endpoint** | `https://apiwallet.dev/mcp` |
| **Transport** | Streamable HTTP (JSON-RPC 2.0 over HTTPS) |
| **Server name** | `oneapi-mcp-gateway` |
| **Version** | `1.0.0` |
| **Protocol** | `2024-11-05` |
| **Auth** | `Authorization: Bearer oa_live_...` or `X-API-Key: oa_live_...` |
| **Pricing** | Pay per successful call, **$0/mo** platform fee |

This repository is the public home for the hosted server: setup docs, the live tool list, and directory metadata. The MCP process itself runs at [apiwallet.dev/mcp](https://apiwallet.dev/mcp).

## Why APIWallet

- **One wallet.** Load a prepaid USD balance once and spend it across every live provider.
- **One key, one MCP URL.** Agents call `https://apiwallet.dev/mcp` instead of wiring a separate vendor account, SDK, and monthly plan for each API.
- **Pay per call.** Successful upstream responses debit the wallet. Failed lookups, timeouts, and invalid requests are documented as `$0.00`. There is no monthly platform subscription.
- **Spend controls.** Keys can carry a daily spend limit and a tool allowlist so an agent cannot drain the wallet.

Current per-call rates live on the site. They change with provider costs, so this README points there instead of copying numbers:

- [API directory and rates](https://apiwallet.dev/apis)
- [REST and MCP reference](https://apiwallet.dev/docs)
- [Comparisons](https://apiwallet.dev/compare)
- [FAQ](https://apiwallet.dev/faq)

The public [API directory](https://apiwallet.dev/apis) lists 28 curated providers. The live MCP catalog currently exposes the 14 tools below. Directory entries marked planned are not MCP tools yet.

## Quick start

1. Create an account at [https://apiwallet.dev](https://apiwallet.dev) and open **Dashboard → API Keys & MCP**.
2. Copy a key. Live keys start with `oa_live_`.
3. Point your MCP client at `https://apiwallet.dev/mcp` and send the key on every request.
4. Confirm the client lists tools such as `serper_google`, `exa_search`, and `firecrawl_scrape`.

Unauthenticated `initialize` succeeds. `tools/list` and `tools/call` require a valid key.

```bash
# Handshake (no key required)
curl -sS https://apiwallet.dev/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"example","version":"1.0.0"}}}'

# List tools (key required)
curl -sS https://apiwallet.dev/mcp \
  -H "Authorization: Bearer oa_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'

# Call a tool
curl -sS https://apiwallet.dev/mcp \
  -H "Authorization: Bearer oa_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"serper_google","arguments":{"endpoint":"search","q":"mcp server","num":5}}}'
```

Machine-readable discovery:

- [MCP discovery card](https://apiwallet.dev/.well-known/mcp.json)
- [Public catalog JSON](https://apiwallet.dev/api/catalog)
- [llms.txt](https://apiwallet.dev/llms.txt)

## Tools

These 14 tools are the live MCP catalog published by APIWallet (`https://apiwallet.dev/api/catalog` and `https://apiwallet.dev/.well-known/mcp.json`, catalog version 10). Pass `"endpoint"` to select a provider service. Full schemas and sample payloads are on [apiwallet.dev/docs](https://apiwallet.dev/docs).

| Tool | Provider | What it does |
| --- | --- | --- |
| `brave_search` | Brave Search API | Independent web, news, image, and video search |
| `dataforseo_serp` | DataForSEO | Live Google SERP, Maps, News, keyword volume, Labs, and OnPage |
| `exa_search` | Exa AI Search | Neural search, page contents, find-similar, and cited answers |
| `serper_google` | Serper | Google web, images, news, videos, places, maps, reviews, shopping, scholar, patents, autocomplete, and webpage scrape |
| `tavily_search` | Tavily | AI research search and URL content extraction |
| `firecrawl_scrape` | Firecrawl | URL to markdown/HTML/JSON, site map, search, and crawl |
| `scrapingbee_scrape` | ScrapingBee | Headless Chrome rendering and rotating-proxy scrape |
| `hunter_email` | Hunter.io | Domain search, email finder, and email verifier |
| `prospeo_enrich` | Prospeo | Person/company enrichment and B2B search |
| `reoon_verify` | Reoon | Quick, SMTP power, and bulk email verification |
| `numverify_phone` | Numverify | Phone validation, carrier, and line type |
| `ipinfo_lookup` | IPinfo | IP geolocation, hostname, and ASN |
| `screenshotone_take` | ScreenshotOne | PNG/JPEG/PDF screenshots with a hosted URL |
| `urlbox_render` | Urlbox | PNG/JPEG/WebP/PDF renders with a hosted URL |

Argument names and provider `endpoint` values are listed in [docs/tools.md](docs/tools.md). A key can be limited to a subset of these tools. `tools/list` then returns only the tools that key is allowed to call.

## Authentication

Create keys in **Dashboard → API Keys & MCP** at [apiwallet.dev](https://apiwallet.dev).

Send the key on every MCP request that lists or calls tools:

```http
Authorization: Bearer oa_live_YOUR_API_KEY
```

or

```http
X-API-Key: oa_live_YOUR_API_KEY
```

Do not commit keys. Prefer your client's secret store or an environment variable. Missing keys return JSON-RPC error `-32001` with `Provide a valid APIWallet key via Authorization: Bearer oa_live_... or X-API-Key header.`

Supported JSON-RPC methods documented by APIWallet: `initialize`, `tools/list`, `tools/call`, and `ping`.

## Client setup

Use Streamable HTTP when the client supports a remote URL. Use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) when the client only speaks stdio. Full steps for each client are in [docs/clients.md](docs/clients.md).

### Cursor

`~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "apiwallet": {
      "url": "https://apiwallet.dev/mcp",
      "headers": {
        "Authorization": "Bearer oa_live_YOUR_API_KEY"
      }
    }
  }
}
```

### Claude Desktop

Claude Desktop's config file launches local stdio servers. Bridge the hosted URL with `mcp-remote`:

```json
{
  "mcpServers": {
    "apiwallet": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://apiwallet.dev/mcp",
        "--header",
        "Authorization: Bearer oa_live_YOUR_API_KEY"
      ]
    }
  }
}
```

You can also add a custom connector with URL `https://apiwallet.dev/mcp` and request header `Authorization` = `Bearer oa_live_YOUR_API_KEY`. See [docs/clients.md](docs/clients.md).

### VS Code / GitHub Copilot

`.vscode/mcp.json`:

```json
{
  "servers": {
    "apiwallet": {
      "type": "http",
      "url": "https://apiwallet.dev/mcp",
      "headers": {
        "Authorization": "Bearer oa_live_YOUR_API_KEY"
      }
    }
  }
}
```

### Windsurf

Cascade remote HTTP config (`serverUrl` + `headers`):

```json
{
  "mcpServers": {
    "apiwallet": {
      "serverUrl": "https://apiwallet.dev/mcp",
      "headers": {
        "Authorization": "Bearer oa_live_YOUR_API_KEY"
      }
    }
  }
}
```

Open the MCP config file from Cascade so you edit the path your build actually reads.

### Claude Code CLI

```bash
claude mcp add --transport http apiwallet https://apiwallet.dev/mcp \
  --header "Authorization: Bearer oa_live_YOUR_API_KEY"
```

Project `.mcp.json` needs `"type": "http"`:

```json
{
  "mcpServers": {
    "apiwallet": {
      "type": "http",
      "url": "https://apiwallet.dev/mcp",
      "headers": {
        "Authorization": "Bearer ${APIWALLET_API_KEY}"
      }
    }
  }
}
```

### n8n MCP Client

1. Add an **MCP Client** node (or **MCP Client Tool** on an AI Agent).
2. Set **Server Transport** to **HTTP Streamable**.
3. Set **MCP Endpoint URL** to `https://apiwallet.dev/mcp`.
4. Set **Authentication** to **Bearer Auth** and store the raw key `oa_live_...` with no `Bearer ` prefix. n8n adds the prefix.

Importable workflow templates, including a company-research agent, Google Sheets lead enrichment, and a rank tracker, are in [examples/n8n](examples/n8n/).

### stdio fallback (`mcp-remote`)

For any client that only launches a local command:

```json
{
  "mcpServers": {
    "apiwallet": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://apiwallet.dev/mcp",
        "--header",
        "Authorization: Bearer oa_live_YOUR_API_KEY"
      ]
    }
  }
}
```

Requires Node.js and `npx`. On Windows, if the header is split on spaces, put the value in `env` and pass `Authorization:${AUTH_HEADER}` as described in the [`mcp-remote` notes](https://www.npmjs.com/package/mcp-remote).

## Listed on Glama

Glama hosts listings for this server so you can inspect it before you connect a client:

- Connector listing: [https://glama.ai/mcp/connectors/dev.apiwallet/apiwallet](https://glama.ai/mcp/connectors/dev.apiwallet/apiwallet)
- Server listing: [https://glama.ai/mcp/servers/ApiWalletDev/apiwallet-mcp](https://glama.ai/mcp/servers/ApiWalletDev/apiwallet-mcp)

From those pages you can browse the server's tools, check its quality score, and try it online with [MCP Inspector](https://glama.ai/mcp/inspector).

## Links

- Website: [https://apiwallet.dev](https://apiwallet.dev)
- Glama connector: [https://glama.ai/mcp/connectors/dev.apiwallet/apiwallet](https://glama.ai/mcp/connectors/dev.apiwallet/apiwallet)
- Glama server: [https://glama.ai/mcp/servers/ApiWalletDev/apiwallet-mcp](https://glama.ai/mcp/servers/ApiWalletDev/apiwallet-mcp)
- MCP hub: [https://apiwallet.dev/mcp](https://apiwallet.dev/mcp)
- REST & MCP docs: [https://apiwallet.dev/docs](https://apiwallet.dev/docs)
- Claude Desktop: [https://apiwallet.dev/mcp/claude-desktop](https://apiwallet.dev/mcp/claude-desktop)
- Cursor: [https://apiwallet.dev/mcp/cursor](https://apiwallet.dev/mcp/cursor)
- Windsurf / Cline: [https://apiwallet.dev/mcp/windsurf-cline](https://apiwallet.dev/mcp/windsurf-cline)
- n8n: [https://apiwallet.dev/mcp/n8n-ai-agents](https://apiwallet.dev/mcp/n8n-ai-agents)
- Config generator: [https://apiwallet.dev/tools/mcp-config-generator](https://apiwallet.dev/tools/mcp-config-generator)
- Source for this documentation: [https://github.com/ApiWalletDev/apiwallet-mcp](https://github.com/ApiWalletDev/apiwallet-mcp)

## Maintainer

APIWallet is built by Esta Mitchell, United Kingdom, 2026.

## License

[MIT](LICENSE)
