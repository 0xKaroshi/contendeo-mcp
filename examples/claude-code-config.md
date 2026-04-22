# Claude Code — Contendeo setup

Add Contendeo as a remote MCP server via the Claude Code CLI.

## One-line install

```bash
claude mcp add --transport http contendeo https://contendeo.app/mcp/
```

On first use, Claude Code will walk you through OAuth sign-in via browser. Sign in with Google or email, approve the client, done.

## Verify it's connected

```bash
claude mcp list
```

You should see `contendeo` listed with status connected.

## Use in a Claude Code session

Just paste a video URL into any conversation. Claude Code will discover the four tools (`quick_transcribe`, `deep_analyze`, `clip_context`, `batch_analyze`) and call the right one based on context.

Example prompts:

```
analyze this tutorial and tell me what settings he changed in the dashboard:
https://youtu.be/<video-id>
```

```
transcribe https://youtu.be/<video-id> and pull out every specific number he mentions
```

```
deep_analyze https://youtu.be/<video-id> — I need the chart values between 14:30 and 18:00
```

## Scope

By default `claude mcp add` adds the server to your current project. To make it available globally across all Claude Code projects:

```bash
claude mcp add --transport http --scope user contendeo https://contendeo.app/mcp/
```

## Removing

```bash
claude mcp remove contendeo
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Connection failed` on first use | OAuth browser window didn't open. Run `claude mcp list --verbose` to see the auth URL and paste it manually. |
| `401 unauthorized` after previously working | Token expired. Re-run `claude mcp add` to trigger the OAuth flow again, or check [contendeo.app/dashboard](https://contendeo.app/dashboard) to confirm account is active. |
| Tool calls return `insufficient_credits` | Check balance at [contendeo.app/dashboard](https://contendeo.app/dashboard). Free tier is 10 credits. |
| Tool calls hang on long videos | `deep_analyze` on videos over ~20 minutes can approach Claude's timeout. Use `clip_context` with a time range instead. |

---

Full docs: [contendeo.app](https://contendeo.app) · Issues: [github.com/0xKaroshi/contendeo-mcp/issues](https://github.com/0xKaroshi/contendeo-mcp/issues)
