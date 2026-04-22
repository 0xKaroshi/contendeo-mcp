# Cursor — Contendeo setup

Cursor supports remote MCP servers via its settings file. Contendeo is a drop-in add.

## Config location

Cursor reads MCP servers from `~/.cursor/mcp.json` (or per-project `.cursor/mcp.json`).

## Add Contendeo

Append to the `mcpServers` object in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "contendeo": {
      "url": "https://contendeo.app/mcp/"
    }
  }
}
```

If the file doesn't exist yet, create it with that content.

## Restart and authenticate

1. Fully quit Cursor (menu → Cursor → Quit Cursor, not just close the window)
2. Reopen Cursor
3. Open Settings → Features → Model Context Protocol
4. You should see `contendeo` listed. Click **Connect** to trigger OAuth.
5. Browser opens to contendeo.app sign-in. Google OAuth or email.
6. Approve the client. Return to Cursor. Tools become available.

## Use in Chat

In Cursor's Chat panel, paste a video URL and prompt. Example:

```
what's the actual configuration he's showing on screen in this tutorial?
https://youtu.be/<video-id>
```

Cursor will route this through Contendeo's `deep_analyze` tool.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Contendeo doesn't appear in MCP settings | Check `~/.cursor/mcp.json` syntax is valid JSON. Run `cat ~/.cursor/mcp.json | python3 -m json.tool` to verify. |
| Connect button greys out | Cursor sometimes caches old MCP states. Restart the app entirely. |
| `Failed to connect to MCP server` | Confirm you can reach [contendeo.app/mcp/](https://contendeo.app/mcp/) in a browser — you should get a 401 response, which is expected. |

---

Full docs: [contendeo.app](https://contendeo.app) · Issues: [github.com/0xKaroshi/contendeo-mcp/issues](https://github.com/0xKaroshi/contendeo-mcp/issues)
