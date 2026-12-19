# Contendeo

**Give your agent eyes.**

Contendeo is the multimodal layer that lets your AI actually see video — not just read its transcript.

![MCP Compatible](https://img.shields.io/badge/MCP-Compatible-00FF41?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
![Status: Live](https://img.shields.io/badge/Status-Live-00FF41?style=flat-square)
![Smithery](https://img.shields.io/badge/Smithery-Ready-8a8a8a?style=flat-square)
[![Contendeo MCP connector](https://glama.ai/mcp/connectors/app.contendeo/contendeo/badges/score.svg)](https://glama.ai/mcp/connectors/app.contendeo/contendeo)
[![0xKaroshi/contendeo-mcp MCP server](https://glama.ai/mcp/servers/0xKaroshi/contendeo-mcp/badges/score.svg)](https://glama.ai/mcp/servers/0xKaroshi/contendeo-mcp)

---

## What it is

Contendeo is a remote MCP server that gives LLMs frame-level context from video — transcription, keyframe vision analysis, OCR, sound events and structured output, unified into a single response your agent can reason over.

Paste a YouTube, Instagram Reels, Twitter/X, TikTok, or direct video URL (.mp4, .webm, .mov) into Claude (or any MCP client). Contendeo downloads, transcribes, extracts keyframes, runs OCR, analyzes visuals and the soundtrack, and returns a structured document. Vimeo links are not supported yet.

Live at **[contendeo.app](https://contendeo.app)**. MCP endpoint: **`https://contendeo.app/mcp?ref=github`** (any address under `https://contendeo.app/mcp` works).

Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=app.contendeo) as `app.contendeo/contendeo` and on [Glama](https://glama.ai/mcp/connectors/app.contendeo/contendeo), where you can browse the tools and check the quality score.

## Why it exists

Transcripts capture what was said. They don't capture what was shown — chart values, UI states, overlays, code on screen, circled regions, dashboard numbers. For any video where the visual layer carries information (trading tutorials, product demos, technical walkthroughs, data dashboards, design reviews), transcript-only analysis misses half the signal.

Contendeo closes that gap.

See the side-by-side comparison at **[contendeo.app/demo](https://contendeo.app/demo)**.

## Tools

Six tools exposed over MCP. Credits are charged per successful call; cache hits are free (an `ask_video` follow-up and a `profile_scan` repeat cost 10) and failed calls are refunded automatically.

| Tool | Credits | What it does |
|---|---|---|
| `quick_transcribe` | 10 | Timestamped transcript only. YouTube captions are used when available, at any video length. |
| `deep_analyze` | 50 | Full multimodal analysis: transcript + keyframe vision + OCR + sound events, with a summary, key claims with timestamps and on-screen values. |
| `clip_context` | 30 (deep) / 10 (quick) | One time range (5 seconds to 30 minutes) of a video of **any length**; only that range is downloaded. |
| `ask_video` | 50 / 30 for a time range / 20 quick / 10 follow-up | Answers one specific question about a video, with timestamped evidence; optional JSON answer schema. |
| `batch_analyze` | each video at its tool's price | Up to 10 videos (each as `quick_transcribe` or `deep_analyze`) plus a cross-video synthesis. |
| `profile_scan` | 50 for the latest 10 videos, 100 for 20, 250 for up to 50 / 10 to repeat the same scan within 6 hours | A public Instagram or TikTok creator or business profile: its latest 10, 20 or up to 50 videos with views, likes, comments, length, song and opening hook, each video's outlier score against the profile's median, the top and bottom 3, and posts per week. Private or ineligible profiles are refused at no charge. |

Full schemas and response formats: [`docs/tools.md`](docs/tools.md).

### Audio

`deep_analyze` and `clip_context` (deep mode) return an optional `analysis.audio` section: sound events with timestamps (e.g. glass breaking, a dog barking, applause, keyboard typing; repeated sounds grouped with every time listed), whether the track is speech, music or other sound, music style and tempo, loudness (LUFS, true peak) and silent gaps. It also names the songs: each identified song with its title, artist and where it plays, from the platform's own music tag (Instagram, TikTok) or audio fingerprinting, and says so when a song could not be identified. `ask_video` answers questions like "what song is playing?" from the same identification. Details: [contendeo.app/docs#audio](https://contendeo.app/docs#audio).

## Limits

- Full-video analysis: videos up to 2 hours.
- Clips (`clip_context`, or `ask_video` with a time range) and YouTube transcripts: videos of any length.
- Live streams can be analyzed once they have ended.

## Installation

Contendeo is a remote MCP server — no local install, no package download. Connect via URL from your MCP client.

### Claude (claude.ai and the desktop app)

Add it as a custom connector: open **Connectors** (Settings → Connectors; on some accounts Customize → Connectors) → **+ Add** → **Add custom connector** → paste `https://contendeo.app/mcp?ref=github` → **Continue** → **Add** → **Connect** and sign in with Google.

Custom connectors work on every Claude plan; the Free plan allows one. On Team and Enterprise plans an Owner adds the connector first, then members click Connect. Step-by-step with pictures: https://contendeo.app/connect

### Claude Code

```bash
claude mcp add --transport http contendeo "https://contendeo.app/mcp?ref=github"
```

Then run `/mcp` and sign in.

### Other MCP clients (Cursor, Continue, Cline, etc.)

Any client that supports remote MCP servers over streamable HTTP with OAuth. Point it at `https://contendeo.app/mcp?ref=github`.

Full walkthrough: [contendeo.app/connect](https://contendeo.app/connect).

## Authentication

Contendeo uses OAuth 2.0 (dynamic client registration, PKCE). First use flow:

1. Your MCP client initiates a connection
2. Browser opens contendeo.app sign-in (Google)
3. Approve the client
4. Token issued, client reconnects, tools become available

New accounts get **250 free credits**. No card required. On the free plan your free credits are then topped up to 200 every 30 days (raised to 200 if you have fewer, never added on top; credits you bought are not touched).

Details: [`docs/authentication.md`](docs/authentication.md).

## Pricing

| Plan | Price | Credits | Notes |
|---|---|---|---|
| Free | $0 | 250 on signup, then topped up to 200 every month | All six tools, no card |
| Pro | $12/month | 1,000/month | Unused credits carry over, cancel anytime |
| Power | $39/month | 5,000/month | Unused credits carry over, cancel anytime |
| Pay as you go | $0.015/credit | packs of 500 ($7.50), 1,000, 2,500, 5,000 | No subscription |

Prices in US dollars. Cache hits are free. Failed analyses are refunded automatically.

Current prices: [contendeo.app/#pricing](https://contendeo.app/#pricing).

## Stack

Under the hood:

- **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** — video download across 1000+ sites
- **[Apify](https://apify.com)** — Instagram Reels fetching
- **[Webshare](https://webshare.io)** — residential proxy pool for YouTube anti-bot
- **[ffmpeg](https://ffmpeg.org)** — audio extraction + keyframe scene detection
- **[Groq Whisper](https://groq.com)** (large-v3) — transcription (YouTube captions first, when available)
- **[EfficientAT](https://github.com/fschmid56/EfficientAT)** (mn10_as, AudioSet, ONNX) — sound events, music and speech share
- **[Tesseract OCR](https://github.com/tesseract-ocr/tesseract)** — deterministic text extraction from frames
- **[Claude Vision](https://www.anthropic.com/api)** (Sonnet 4.6) — visual frame analysis
- **[Supabase](https://supabase.com)** — auth + Postgres
- **[Redis](https://redis.io)** — URL-hash result cache
- **FastAPI + MCP Python SDK** — server, streamable HTTP transport
- **Traefik** — SSL termination + routing

## Links

- Landing — [contendeo.app](https://contendeo.app)
- Demo — [contendeo.app/demo](https://contendeo.app/demo)
- MCP endpoint — `https://contendeo.app/mcp?ref=github`
- Setup guide — [contendeo.app/connect](https://contendeo.app/connect)
- Dashboard — [contendeo.app/dashboard](https://contendeo.app/dashboard)
- Docs — [contendeo.app/docs](https://contendeo.app/docs) and [`docs/`](docs/)
- Server card — [contendeo.app/.well-known/mcp/server-card.json](https://contendeo.app/.well-known/mcp/server-card.json)

## Support

Questions, bug reports, feature requests: [open an issue](https://github.com/0xKaroshi/contendeo-mcp/issues).

Commercial/partnership inquiries: [@0xKaroshi](https://x.com/0xKaroshi) on X.

## License

MIT — covers this wrapper repo (documentation, examples, manifest). The production server source is not open-sourced.

See [`LICENSE`](LICENSE).

---

*Contendeo — every frame, every word, every edge.*
