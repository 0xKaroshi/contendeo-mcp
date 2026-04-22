# Sample prompts

Real prompts showing what each Contendeo tool unlocks. Paste any of these into Claude (Desktop, Code, or Cursor) once Contendeo is connected.

Replace video URLs with real ones.

---

## `quick_transcribe` — audio-only transcription

Fast and cheap (1 credit). Use when you only need what was *said*, not what was shown.

**Extract every mentioned number.**
```
transcribe https://youtu.be/<id> and list every specific number, price, percentage, or metric he mentions — with timestamps
```

**Find every mention of a term.**
```
transcribe this podcast episode and show me every time they mention "agentic" in context: https://youtu.be/<id>
```

**Speaker-segmented summary.**
```
transcribe https://youtu.be/<id> — it's a three-person panel. Group the transcript by speaker and summarize each person's core argument.
```

**Multi-language handling.**
```
this video switches between English and Spanish. Transcribe it and translate the Spanish sections inline: https://youtu.be/<id>
```

---

## `deep_analyze` — full multimodal

The core tool (5 credits). Transcript + keyframe vision + OCR in one structured output. Use whenever the visual layer carries information.

**Trading tutorial — extract the setup.**
```
analyze this tutorial: https://youtu.be/<id>
I need: (1) the exact indicator settings he configured, (2) the entry/exit prices he demonstrated, (3) the chart pattern names he drew, and (4) any risk management rules he stated.
```

**Dashboard / product demo — extract the UI state.**
```
deep_analyze https://youtu.be/<id>
This is a product walkthrough. Tell me every feature he clicked, every form field he filled out, and any metrics visible on the dashboard.
```

**Conference talk — extract slide content.**
```
analyze this keynote: https://youtu.be/<id>
Pull the text from every slide, the speaker's key claims, and note any data visualizations with their actual values.
```

**Technical deep-dive — extract code + architecture.**
```
deep_analyze https://youtu.be/<id>
Extract any code shown on screen verbatim, describe any architecture diagrams, and list the libraries/tools he mentioned.
```

**Cooking / DIY — extract measurements.**
```
analyze this recipe video: https://youtu.be/<id>
Give me the exact ingredient quantities shown on screen (often different from what's spoken), cooking temperatures, and timings.
```

---

## `clip_context` — specific time range

Surgical analysis of a segment. Costs 1 credit (quick) or 3 credits (deep), regardless of full video length. Use when you only care about a portion.

**Deep analysis of a specific chart.**
```
clip_context https://youtu.be/<id>
start: 14:30
end: 18:00
mode: deep
I need the exact values shown on the chart in this segment.
```

**Transcript of a single answer in a long interview.**
```
clip_context https://youtu.be/<id>
start: 47:15
end: 52:40
mode: quick
Just transcribe what the guest says in response to the question about AI safety.
```

**Compare two segments of the same video.**
```
clip_context https://youtu.be/<id> from 08:00 to 12:00 in deep mode
then clip_context the same video from 34:00 to 38:00 in deep mode
compare what he's showing in the first vs second segment — what changed in the setup?
```

---

## `batch_analyze` — multiple videos in parallel

Per-video rate with 10% discount at 5+ videos. Returns individual results + cross-video synthesis.

**Competitor research across multiple demos.**
```
batch_analyze these five competitor product demos: [url1, url2, url3, url4, url5]
For each: summarize the core value prop, list the features shown on screen, and extract any pricing mentioned.
Then tell me what features appear in most/all of them vs what's unique to each.
```

**Consistency check across a creator's content.**
```
batch_analyze these three videos from the same creator: [url1, url2, url3]
What claims/predictions does he make that appear in multiple videos? Where does he contradict himself?
```

**Multi-source research synthesis.**
```
batch_analyze these conference talks on the same topic: [url1, url2, url3, url4]
For each talk, extract the speaker's thesis and main supporting evidence. Then synthesize: where do they agree, where do they disagree, and what's the emerging consensus vs the open questions?
```

**Training data extraction.**
```
batch_analyze these six tutorial videos: [url1..url6]
For each, extract the step-by-step workflow shown. I'm building a reference guide and need the common patterns across all six.
```

---

## Prompting tips

- **Be specific about what you want extracted.** "Summarize this video" works but wastes Contendeo's value. "Extract every on-screen price, config value, and chart label" plays to the visual layer.
- **Call the tool by name when you want a specific one.** Saying "deep_analyze this" overrides Claude's default choice and forces the full multimodal pipeline.
- **Use `clip_context` aggressively on long videos.** A 2-hour podcast where you only care about 3 minutes costs 1-3 credits with `clip_context` vs 5 credits for `deep_analyze` on the whole thing (and faster).
- **Cache hits are free.** If someone else already analyzed the same URL with the same tool + params, you pay zero credits.
- **Ask follow-ups in the same Claude conversation.** The analysis stays in context — you can drill into details without re-calling the tool.

---

For full tool schemas and output format: [`../docs/tools.md`](../docs/tools.md)
For pricing details: [`../docs/pricing.md`](../docs/pricing.md)
