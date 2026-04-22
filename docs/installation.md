# Installation

Contendeo is a remote MCP server. There's nothing to download — you connect your MCP client to `https://contendeo.app/mcp/` over streamable HTTP and authenticate with OAuth.

## Prerequisites

1. An MCP client that supports **remote servers over streamable HTTP**. Currently tested and working:
   - Claude Desktop (latest)
   - Claude Code (CLI)
   - Cursor (latest)
   - Any client implementing MCP streamable HTTP transport
2. A Contendeo account (free tier: 10 credits on signup, no card). Sign up at [contendeo.app](https://contendeo.app).

## By client

### Claude Desktop

Edit your `claude_desktop_config.json`:

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux:** `~/.config/Claude/claude_desktop_config.json`

Add Contendeo under `mcpServers`:

```json
{
  "mcpServers": {
    "contendeo": {
      "url": "https://contendeo.app/mcp/"
    }
  }
}
```

If you already have other MCP servers, add `contendeo` alongside them inside the existing `mcpServers` object — don't create a second one.

Fully quit and relaunch Claude Desktop. On first use, OAuth flow triggers automatically.

### Claude Code

```bash
claude mcp add --transport http contendeo https://contendeo.app/mcp/
```

Add `--scope user` to make it available across all your Claude Code projects:

```bash
claude mcp add --transport http --scope user contendeo https://contendeo.app/mcp/
```

Verify:

```bash
claude mcp list
```

See [`examples/claude-code-config.md`](../examples/claude-code-config.md) for more detail.

### Cursor

Edit `~/.cursor/mcp.json` (or `.cursor/mcp.json` for per-project):

```json
{
  "mcpServers": {
    "contendeo": {
      "url": "https://contendeo.app/mcp/"
    }
  }
}
```

Fully quit and relaunch Cursor. Open Settings → Features → Model Context Protocol. Click **Connect** next to `contendeo` to trigger OAuth.

See [`examples/cursor-config.md`](../examples/cursor-config.md) for more detail.

### Other MCP clients (Continue, Cline, custom)

Any client that supports remote MCP servers over streamable HTTP should work. Point it at:

```
https://contendeo.app/mcp/
```

Transport: `streamable-http`. Auth: OAuth 2.0 (client should auto-discover via `WWW-Authenticate` header on initial 401).

If your client requires explicit OAuth discovery URLs:

- Authorization server metadata: `https://contendeo.app/.well-known/oauth-authorization-server`
- Protected resource metadata: `https://contendeo.app/.well-known/oauth-protected-resource`

## First-use OAuth flow

The first time any MCP client tries to call a Contendeo tool:

1. Client sends request with no bearer token
2. Server returns `401` with `WWW-Authenticate: Bearer` header pointing to OAuth discovery
3. Client opens your default browser to `contendeo.app/auth/authorize`
4. Sign in with Google or email (create account if needed — 10 free credits)
5. Approve the MCP client
6. Browser redirects back, token is issued
7. Client retries the tool call with the bearer token

Subsequent calls from the same client use the cached token.

See [`authentication.md`](authentication.md) for the full OAuth spec walkthrough.

## Verifying the install

Paste this into any Claude conversation after connecting Contendeo:

```
what MCP tools do you have available from contendeo?
```

Claude should list: `quick_transcribe`, `deep_analyze`, `clip_context`, `batch_analyze`.

If the tools don't appear, see [`faq.md`](faq.md) or open an issue.
