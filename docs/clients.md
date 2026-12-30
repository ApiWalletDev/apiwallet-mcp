# Client setup

All clients talk to the same hosted server:

- **URL:** `https://apiwallet.dev/mcp`
- **Transport:** Streamable HTTP
- **Auth:** `Authorization: Bearer oa_live_YOUR_API_KEY` or `X-API-Key: oa_live_YOUR_API_KEY`

Replace `oa_live_YOUR_API_KEY` with a key from [apiwallet.dev](https://apiwallet.dev) → **Dashboard → API Keys & MCP**. Prefer environment variables or the client's secret store over committing a key.

If a client cannot open a remote HTTP MCP server, use the [stdio fallback](#stdio-fallback-mcp-remote).

Official APIWallet guides:

- [Claude Desktop](https://apiwallet.dev/mcp/claude-desktop)
- [Cursor](https://apiwallet.dev/mcp/cursor)
- [Windsurf, Cline, and Roo Code](https://apiwallet.dev/mcp/windsurf-cline)
- [n8n and agent frameworks](https://apiwallet.dev/mcp/n8n-ai-agents)
- [Config generator](https://apiwallet.dev/tools/mcp-config-generator)

## Cursor

Cursor supports remote MCP servers with `url` and `headers`.

1. Create or edit `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (this project).
2. Add:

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

3. Reload MCP in Cursor Settings and confirm the APIWallet tools appear.

Cursor interpolates `${env:NAME}` in `url` and `headers` if you prefer not to paste the key.

## Claude Desktop

`claude_desktop_config.json` starts local stdio servers. It does not take a remote `url` block. Use one of the two options below.

Config file locations:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

Open it from **Settings → Developer → Edit Config**, then restart Claude Desktop.

### Option A: custom connector (remote HTTP)

1. Open Claude **Settings → Connectors → Add custom connector**.
2. Set the remote MCP server URL to `https://apiwallet.dev/mcp`.
3. Authenticate with a request header. Header name `Authorization`, value `Bearer oa_live_YOUR_API_KEY` (include the `Bearer ` prefix).
4. Add the connector and enable it in chat.

Claude connects to custom URL connectors from Anthropic's infrastructure, so the server must be reachable on the public internet. `https://apiwallet.dev/mcp` is.

### Option B: `mcp-remote` in the desktop config

This is the config published on [apiwallet.dev/mcp/claude-desktop](https://apiwallet.dev/mcp/claude-desktop):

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

Requires Node.js so `npx` can run `mcp-remote`.

## VS Code / GitHub Copilot

VS Code uses `.vscode/mcp.json` with a `servers` object. Remote servers need `"type": "http"`.

1. Open the workspace in VS Code with GitHub Copilot enabled.
2. Create `.vscode/mcp.json`:

```json
{
  "servers": {
    "apiwallet": {
      "type": "http",
      "url": "https://apiwallet.dev/mcp",
      "headers": {
        "Authorization": "Bearer ${input:apiwallet-api-key}"
      }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "apiwallet-api-key",
      "description": "APIWallet API key (oa_live_...)",
      "password": true
    }
  ]
}
```

VS Code stores the prompted key in secret storage. You can also put the header value inline for a personal machine, but do not commit that file.

3. Start the server from the `mcp.json` CodeLens or **MCP: List Servers**, then use the tools from Copilot Chat in Agent mode.

You can also run **MCP: Add Server**, choose **HTTP**, and enter `https://apiwallet.dev/mcp`.

## Windsurf

Cascade supports Streamable HTTP with `serverUrl` (or `url`) and `headers`.

1. In Cascade, choose **Open MCP config file**. Current docs place that file at:
   - macOS / Linux: `~/.config/devin/mcp_config.json`
   - Windows: `%AppData%/devin/mcp_config.json`
   - Older editor discovery path: `~/.codeium/windsurf/mcp_config.json`
2. Add:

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

3. Save and press refresh in the MCP panel.

Cascade interpolates `${env:NAME}` in `headers`. Example: `"Authorization": "Bearer ${env:APIWALLET_API_KEY}"`.

Cline and Roo Code can use the same hosted URL. Follow [apiwallet.dev/mcp/windsurf-cline](https://apiwallet.dev/mcp/windsurf-cline) if those clients need a product-specific settings screen.

## Claude Code CLI

HTTP is the recommended transport for remote servers.

```bash
claude mcp add --transport http apiwallet https://apiwallet.dev/mcp \
  --header "Authorization: Bearer oa_live_YOUR_API_KEY"
```

Check the connection with `/mcp` inside Claude Code.

For a project-scoped `.mcp.json`, include `"type": "http"`. A `url` without `type` is treated as a stdio server and skipped:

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

Use a variable name of your own, such as `APIWALLET_API_KEY`. Claude Code treats some credential variable names as empty in remote `headers`.

## n8n MCP Client node

Use **MCP Client** to call one tool as a workflow step. Use **MCP Client Tool** when an AI Agent should choose tools.

1. Add the node.
2. **Server Transport:** `HTTP Streamable` (default on current node versions). If the node only shows **SSE Endpoint**, delete it and add a fresh MCP Client node.
3. **MCP Endpoint URL:** `https://apiwallet.dev/mcp`
4. **Authentication:** `Bearer Auth`
5. Create a Bearer credential whose token is the raw key `oa_live_...`. Do not include the `Bearer ` prefix; n8n adds it.
6. After the credential is saved, the **Tool** list should populate from `tools/list`.
7. Set **Input Mode** to **JSON** for tools with nested arguments.

Header Auth also works: name `Authorization`, value `Bearer oa_live_YOUR_API_KEY`.

REST calls from an n8n **HTTP Request** node remain available at `https://apiwallet.dev/v1/...` with the same key. See [apiwallet.dev/docs](https://apiwallet.dev/docs).

Ready-to-import workflows are in [examples/n8n](../examples/n8n/).

## stdio fallback (`mcp-remote`)

Use this for any client that only supports stdio:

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

Equivalent shell form:

```bash
npx -y mcp-remote https://apiwallet.dev/mcp \
  --header "Authorization: Bearer oa_live_YOUR_API_KEY"
```

`mcp-remote` speaks Streamable HTTP to `https://apiwallet.dev/mcp` and presents a stdio server to the local client.

### Windows header spacing

Some desktop hosts split `--header` values on spaces. If that happens, keep the secret in `env` and omit the space after the colon in `args`:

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
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Bearer oa_live_YOUR_API_KEY"
      }
    }
  }
}
```

## Verify the connection

After the client connects:

1. Confirm the tool list includes names such as `serper_google` and `firecrawl_scrape`.
2. Ask for a cheap read, for example: `Use ipinfo_lookup to look up 8.8.8.8`.
3. If the client reports 401, the key is missing, revoked, or not allowed for MCP.

`initialize` without a key returns:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2024-11-05",
    "capabilities": { "tools": { "listChanged": false } },
    "serverInfo": { "name": "oneapi-mcp-gateway", "version": "1.0.0" }
  }
}
```
