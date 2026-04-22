# FAQ

Common questions, troubleshooting, and known limits.

## General

### What's the difference between Contendeo and just asking Claude to watch a YouTube video?

Claude can't watch videos directly. MCP clients with video support typically only read transcripts — which means they miss everything that's shown on screen. Contendeo extracts keyframes, runs OCR and vision analysis on each, and combines that with the transcript into one unified output. See [contendeo.app/demo](https://contendeo.app/demo) for a side-by-side comparison.

### Which platforms are supported?

- YouTube (including Shorts)
- Instagram (Reels, posts with video)
- Vimeo
- Twitter/X (native video)
- TikTok
- Direct video URLs (MP4, WebM, MOV, etc.)

Private, age-restricted, or geo-blocked videos cannot be processed. Live streams are not supported (the video must be a finalized recording).

### How long can a video be?

- `quick_transcribe`: up to 2 hours
- `deep_analyze`: up to 2 hours, but videos over ~20 minutes may hit MCP client timeouts. Use `clip_context` for long content.
- `clip_context`: any video length; the clip itself must be ≤ 30 minutes
- `batch_analyze`: each video follows the same limits as its chosen mode

### Is there a free trial?

Yes. Every new account gets 10 credits on signup. No card required. That's enough for:

- 10 `quick_transcribe` calls, or
- 2 `deep_analyze` calls, or
- 10 `clip_context` (quick) calls

Cache hits don't consume credits, so effective usage is usually higher.

## Setup & connection

### The MCP client doesn't show Contendeo tools after connecting.

Check in order:
1. Did you fully **quit and relaunch** the client (not just close the window)? Claude Desktop and Cursor require a full restart to pick up MCP config changes.
2. Is the URL exactly `https://contendeo.app/mcp/` (with trailing slash)? Some clients are strict.
3. Did the OAuth flow complete? Sign in to [contendeo.app/dashboard](https://contendeo.app/dashboard) — if the client shows up under "Connected Clients", the OAuth part succeeded.
4. Does your MCP client support **remote servers over streamable HTTP**? Some older clients only support stdio or SSE.

### OAuth browser window didn't open.

Some MCP clients assume a default browser is configured but fail silently if not. Workarounds:

- Claude Code: run `claude mcp list --verbose` to see the auth URL and paste it manually
- Claude Desktop / Cursor: check the client's console/logs for an auth URL; paste manually

If nothing surfaces an auth URL, contact support with your client name and OS.

### "unverified app" warning during Google OAuth.

Google flags new OAuth clients until verification is complete. This is Google's standard process, not a Contendeo issue. Click "Advanced" → "Go to contendeo.app" to proceed. The warning will disappear once Google verification finishes.

### Can I use Contendeo without OAuth (API key)?

Not currently. The MCP spec requires OAuth for remote servers that handle user-scoped resources. Token-based API access for non-MCP integrations is on the roadmap but not available yet.

## Usage

### Why did my `deep_analyze` call time out?

Most likely the video is long enough that processing exceeded the MCP client's request timeout (typically 300 seconds).

Fixes:
- Use `clip_context` to analyze specific segments
- Use `quick_transcribe` first to identify which segments matter, then `clip_context` on those
- For long content analysis at scale, Power plan offers webhook callbacks (in progress)

### A tool returned `platform_blocked`.

The hosting platform is currently rate-limiting or blocking our fetch. YouTube in particular has aggressive anti-bot measures that occasionally affect Contendeo's proxy pool. Retry in a few minutes. If it persists for over an hour, open an issue.

### The output is missing information I know is in the video.

A few possible causes:
- **Text is too small or blurred** — OCR has a floor; text under ~12px or heavily motion-blurred may not be extracted
- **The information appears during a rapid cut** — keyframe extraction uses scene detection; very brief shots may be skipped
- **Wrong focus mode** — if the content is technical (code, dashboards, diagrams) try `focus: "technical"`; crypto content benefits from `focus: "crypto"`
- **Language mismatch** — non-English transcripts default to original language; explicitly request translation in your prompt

### Can I cache-bust a specific video?

Yes. Email support with the video URL and we'll manually invalidate the cache. Self-serve cache invalidation is on the roadmap.

### Can I get raw keyframes or transcripts as files?

Not currently. The tool returns structured JSON; extraction of raw assets (keyframe images, SRT files, etc.) is on the roadmap for Power+ tiers.

## Billing

### I was charged for a failed job.

Credits are deducted at the start of processing and auto-refunded on failure. The refund typically appears within a minute in your transaction history. If it's been more than 5 minutes and you're still showing the deduction, contact support.

### My monthly credits reset, but I had unused credits from last month. Where did they go?

Unused credits roll over up to your plan's cap:
- Pro: up to 200 total
- Power: up to 1,000 total
- Free / PAYG: no rollover

Anything beyond the cap is forfeited at month-end.

### Can I pause my subscription?

Not directly. Downgrade to Free, then upgrade again when you need it. Your account and usage history are preserved.

## Privacy & data

### Does Contendeo store the videos I analyze?

No. Videos are downloaded to ephemeral processing storage, transcribed and analyzed, then **deleted within minutes**. We don't retain video files.

### What about the transcripts and analyses?

Tool output is cached (URL-keyed, 7-day TTL) to enable free cache hits across users. The cache stores the analysis, not the video. If you want your own analyses excluded from the shared cache, email support.

### Is my account data shared with third parties?

No. See [contendeo.app/privacy](https://contendeo.app/privacy) for the full policy.

## Still stuck?

[Open an issue](https://github.com/0xKaroshi/contendeo-mcp/issues) with:

- MCP client name and version
- OS and version
- The prompt or tool call that failed
- Any error codes or messages
- (If applicable) the video URL — we may need it for reproduction

For billing or account issues, use the support link from your dashboard instead of a public GitHub issue.
