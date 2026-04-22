# Tools reference

Contendeo exposes four MCP tools. This document is the canonical reference for each — input schema, output structure, credit cost, and edge cases.

All four tools accept video URLs from YouTube, Instagram Reels, Vimeo, Twitter/X, TikTok, and direct video URLs (MP4, WebM, etc.). URL normalization (tracking param stripping, mobile URL rewriting) happens server-side.

---

## `quick_transcribe`

Fast audio-only transcription with timestamped segments.

**Credits:** 1
**Typical latency:** 5–15 seconds for a 10-minute video

### Input

| Field | Type | Required | Description |
|---|---|---|---|
| `video_url` | string | yes | URL of the video to transcribe |
| `language` | string | no | ISO 639-1 code (e.g., `"en"`, `"es"`). Defaults to auto-detection |

### Output

```json
{
  "status": "completed",
  "video": {
    "url": "https://youtube.com/watch?v=...",
    "title": "...",
    "channel": "...",
    "duration_seconds": 842,
    "platform": "youtube"
  },
  "transcript": {
    "language_detected": "en",
    "segments": [
      {
        "start": 0.0,
        "end": 4.2,
        "text": "Welcome back to the channel..."
      }
    ],
    "full_text": "...",
    "word_count": 1840
  },
  "meta": {
    "credits_charged": 1,
    "credits_remaining": 47,
    "processing_time_ms": 8200,
    "cache_hit": false
  }
}
```

### When to use

- Podcasts, interviews, voice-only content
- Generating searchable text from long videos
- Multi-language content where you need transcription + translation
- Any case where the visual layer doesn't carry meaningful information

### When NOT to use

If the video contains charts, code, UI, dashboards, or any on-screen information you care about, use `deep_analyze` instead. `quick_transcribe` will miss it.

---

## `deep_analyze`

Full multimodal analysis. Combines transcription, keyframe vision analysis, and OCR into a unified structured output.

**Credits:** 5
**Typical latency:** 30–90 seconds depending on video length

### Input

| Field | Type | Required | Description |
|---|---|---|---|
| `video_url` | string | yes | URL of the video to analyze |
| `focus` | string | no | `"general"`, `"technical"`, `"crypto"`. Tunes the vision prompts for specific domains. Defaults to `"general"` |

### Output

```json
{
  "status": "completed",
  "video": {
    "url": "...",
    "title": "...",
    "channel": "...",
    "duration_seconds": 2340,
    "platform": "youtube"
  },
  "analysis": {
    "summary": "High-level summary of the video's content",
    "key_claims": [
      {
        "claim": "Specific assertion extracted from the content",
        "timestamp": "12:34",
        "source": "audio | visual | both"
      }
    ],
    "visual_assets": [
      {
        "timestamp": "15:22",
        "type": "chart | diagram | ui | code | text",
        "description": "What this frame shows",
        "extracted_data": {
          "...": "..."
        }
      }
    ],
    "entities_mentioned": {
      "people": [],
      "organizations": [],
      "products": [],
      "other": []
    },
    "transcript": {
      "segments": [ "..." ],
      "full_text": "..."
    }
  },
  "meta": {
    "credits_charged": 5,
    "credits_remaining": 42,
    "processing_time_ms": 54300,
    "cache_hit": false,
    "tools_used": ["transcription", "ocr", "vision"]
  }
}
```

### Focus modes

- **`general`** (default) — balanced extraction, works for most content
- **`technical`** — biases vision prompts toward code, architecture diagrams, config values, terminal output
- **`crypto`** — biases toward chart indicators, token tickers, contract addresses, DeFi dashboards, trading UI

Focus mode does not change the credit cost. It only tunes the vision prompts.

### When to use

- Product demos and walkthroughs
- Trading tutorials with charts/indicators
- Conference talks with slides
- Technical deep-dives with code or diagrams
- Any video where what's shown is as important as what's said

### Timeout note

Videos longer than ~20 minutes can approach the MCP client-side request timeout. For long content, use `clip_context` to analyze specific segments, or split the video into logical chunks.

---

## `clip_context`

Analyze a specific time range of a video. Costs are flat per call, regardless of total video length.

**Credits:** 1 (quick mode) or 3 (deep mode)
**Typical latency:** 10–30 seconds

### Input

| Field | Type | Required | Description |
|---|---|---|---|
| `video_url` | string | yes | URL of the video |
| `start_time` | string | yes | Timestamp (`"MM:SS"`, `"HH:MM:SS"`, or seconds as string) |
| `end_time` | string | yes | Timestamp (same format as start) |
| `mode` | string | no | `"quick"` (transcription only) or `"deep"` (full multimodal). Defaults to `"quick"` |

### Output

Same structure as `quick_transcribe` (for `mode: quick`) or `deep_analyze` (for `mode: deep`), but scoped to the specified time range. The `video` block still reports the full video's metadata.

### When to use

- Long videos where you only care about a specific segment
- Analyzing a single chart or demo that appears at a known timestamp
- Comparing two segments of the same video (run twice with different ranges)
- Cost optimization on long content

### Range limits

- Minimum range: 5 seconds
- Maximum range: 30 minutes (beyond this, use full `deep_analyze` or split into multiple calls)

---

## `batch_analyze`

Process multiple videos in parallel. Returns individual analyses plus cross-video synthesis (common themes, entity overlap, contradictions).

**Credits:** Per-video rate (1 or 5 depending on mode). 10% discount on 5+ videos.
**Typical latency:** Scales with longest video in batch, not sum — processing is parallel.

### Input

| Field | Type | Required | Description |
|---|---|---|---|
| `video_urls` | array of strings | yes | List of video URLs (max 10) |
| `mode` | string | no | `"quick"` or `"deep"`. Defaults to `"quick"` |

### Output

```json
{
  "status": "completed",
  "results": [
    {
      "video_url": "...",
      "analysis": { "...": "..." }
    }
  ],
  "synthesis": {
    "common_themes": [],
    "shared_entities": {
      "people": [],
      "products": [],
      "organizations": []
    },
    "contradictions": [
      {
        "topic": "...",
        "source_videos": ["...", "..."],
        "divergent_claims": [ "...", "..." ]
      }
    ]
  },
  "meta": {
    "credits_charged": 13,
    "credits_remaining": 29,
    "videos_processed": 5,
    "discount_applied": "10%",
    "cache_hits": 1
  }
}
```

### Credit math

- Quick mode: 1 credit per video
- Deep mode: 5 credits per video
- 10% discount applied when `video_urls.length >= 5`
- Cache hits still free (don't count toward discount threshold)

Example: 5 videos, deep mode = (5 × 5) × 0.9 = 22.5 → rounded up to **23 credits**

### When to use

- Competitor research (compare multiple product demos)
- Creator consistency checks (look for contradictions across their content)
- Multi-source synthesis (several takes on the same topic)
- Training data extraction from a playlist

### Limits

- Max 10 URLs per call
- If any individual URL fails, that video is marked `"status": "failed"` in the results but the batch continues
- Partial batch failures are refunded per-video

---

## Cache behavior

All four tools share a URL-hash cache. A repeat call on the same URL with the same parameters returns cached results **for free** (zero credits).

- Cache keyed on: normalized URL + tool name + parameters (e.g., `focus`, `mode`, time range)
- Cache TTL: 7 days
- Cache scope: **global** — benefits all Contendeo users, not just the original caller
- Cache hits are flagged in response meta (`cache_hit: true`)

If you need a fresh analysis (e.g., the video was re-uploaded), contact support — manual cache invalidation is available on request.

---

## Error responses

All tools return structured errors instead of raw exceptions:

```json
{
  "status": "failed",
  "error": {
    "code": "invalid_url | video_too_long | platform_blocked | insufficient_credits | processing_failed",
    "message": "Human-readable explanation",
    "details": { "...": "..." }
  },
  "meta": {
    "credits_charged": 0,
    "credits_remaining": 47
  }
}
```

Credits are **not charged** on failures. If credits were deducted at the start of processing and the job later failed, they are auto-refunded.

## Rate limits

Per-account rate limits:

- Free / Pro: 10 requests/minute
- Power: 30 requests/minute
- PAYG: scales with plan attached to the card on file

Exceeding rate limits returns HTTP 429 with `Retry-After` header.

---

See [`pricing.md`](pricing.md) for plan details and billing rules. See [`faq.md`](faq.md) for common issues.
