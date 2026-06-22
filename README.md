# StreamMind — Streaming Agent #2: Marketing Copy Generator

**Part of the [StreamMind](https://github.com/YOUR_USERNAME) AI Product Builder portfolio — 27 agents across streaming, PM automation, and pharma.**

## What it does

Takes a single Notion title brief (synopsis, audience, key beats) and generates six surface-specific marketing copy variants — each taking a different angle on the same story:

| Surface | Max chars |
|---|---|
| Trailer Hook | 80 |
| Social Caption | 280 |
| Email Subject | 60 |
| Push Notification | 90 |
| App Store Description | 170 |
| Homepage Hero | 120 |

Output writes to a Notion "Copy Drafts" database and posts a summary to Slack #copy-review.

## Architecture

12-module Make.com scenario:
Scheduler → Notion Search Database Items → Iterator → Set Variable (system_prompt) → Set Variable (user_message) → Create JSON → HTTP Anthropic API → Set Variable (cleaned_json) → Parse JSON → Notion Create Database Item → Slack → Notion Update Database Item

**Stack:** Make.com · Notion · Claude API (Sonnet 4.5) · Slack

## Key design decision: flat schema over arrays

The Claude prompt originally returned a `variants[]` array with 6 objects. Make's chip picker can't address specific array positions — it only offers `variants[]: copy` which iterates all 6, not `variants[1].copy` vs `variants[2].copy`.

**Fix:** Flattened the output schema to 19 individual fields (`trailer_hook_copy`, `trailer_hook_angle`, `trailer_hook_confidence`, `social_caption_copy`, etc.). Each field maps 1-to-1 to a Notion database column via Make's chip picker. No `get()`, no `map()`, no array index gymnastics.

This is order-independent by design — the array approach depended on Claude returning surfaces in the same order every time (not guaranteed).

## Sample briefs tested

Three briefs with deliberately different voice registers:

1. **The Light Between Tides** — prestige drama, hushed and literary
2. **Last Call at Neon City** — genre-stylized, neon-propulsive
3. **Crumbs** — gentle comfort reality

All three processed end-to-end with distinct voice registers confirmed across all six surfaces.

## Prompt design

- Six mandatory angles enforced: emotional, plot-tease, audience-callout, mood, character-led, premise-shock — prevents the "six slight rewordings" failure mode
- On-brand confidence score (1-10) per variant surfaces which need the most editing
- Overall brand note captures the tonal through-line across all six variants
- Fence prevention at the prompt level ("Begin with { and end with }") instead of post-processing string-replace

## Problems solved during build

| Problem | Solution |
|---|---|
| Make's Watch Data Source Items trigger unreliable for Notion | Replaced with Scheduler + Search Database Items (filter: Generate = true AND Status ≠ Drafted) |
| Notion rich-text object chips don't return plain text | Drill into plain-text sub-fields in the chip picker |
| Claude wraps JSON in markdown fences | Prompt-level fix ("Begin with { and end with }") — cleaner than post-processing strip |
| Make can't address array positions in chip picker | Flattened output schema from 6-object array to 19 flat fields |

## What "shipped" looks like

- [x] 3 sample briefs processed end-to-end
- [x] Copy Drafts database populated with 6 distinct variants per brief
- [x] Slack #copy-review notifications delivered
- [x] Voice differentiation confirmed across 3 different registers
- [x] No reprocessing on second run (Status flag prevents re-trigger)

## Related agents

- [Streaming #1 — Content Tagger](https://github.com/YOUR_USERNAME/streammind-streaming1-content-tagger) — catalog tagging with controlled vocabulary
- [Streaming #8 — A/B Analyzer](https://github.com/YOUR_USERNAME/streammind-streaming8-ab-analyzer) — experiment analysis with structured recommendations
- [Streaming #13 — Monday Digest](https://github.com/YOUR_USERNAME/streammind-streaming13-monday-digest) — weekly viewership analytics

## License

MIT