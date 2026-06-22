# StreamMind — Streaming Agent #1: Content Tagger

**Part of the [StreamMind](https://github.com/shreya-patel-PM) AI Product Builder portfolio — 27 agents across streaming, PM automation, and pharma.**

## What it does

Reads each title's synopsis and metadata from the StreamMind Airtable catalog, picks 5–8 tags from a fixed controlled vocabulary of 35 tags across 6 categories, records a confidence score (1–10) and reasoning, and writes all fields back to the catalog.

The controlled vocabulary is the engineering judgment most "AI tagger" demos miss. Without it, Claude generates freeform tags ("Heartwarming," "Atmospheric Vibe") that are useless for downstream recommendation systems. Constraining to a fixed taxonomy is what makes the output production-grade.

## Architecture

9-module Make.com scenario:
Airtable Search Records (filter: Tag Status = Untagged)

→ Iterator

→ Set Variable (system_prompt — 35-tag vocabulary + 6 rules)

→ Set Variable (user_message — title + synopsis + metadata)

→ Create JSON (assembles Anthropic API body)

→ HTTP Claude API (body is the Create JSON output, no manual JSON)

→ Set Variable (strip markdown fences from response)

→ Parse JSON

→ Airtable Update Record (writes 4 fields, marks Tag Status = AI Tagged)

**Stack:** Make.com · Airtable · Claude API (Sonnet 4.5)

## The taxonomy (locked controlled vocabulary)

35 tags across 6 categories. Agent picks 5–8 per title.

| Category | Tags |
|---|---|
| Mood | Atmospheric, Comforting, Intense, Melancholy, Playful, Suspenseful, Uplifting |
| Pace | Slow-Burn, Twisty, Fast-Paced, Meditative, Procedural |
| Themes | Family, Grief, Class, Identity, Justice, Power, Memory, Survival, Coming-of-Age |
| Setting | Urban, Rural, Coastal, Period, Near-Future, International |
| Format | Ensemble, Single-Lead, Anthology, Interconnected-Stories |
| Audience | Adult-Drama, Crossover, Family-Friendly, YA-Adjacent |

## Prompt design

System prompt enforces 6 rules:

1. **Controlled vocabulary only** — pick from the 35 tags, never invent synonyms or variants
2. **Specific over generic** — prefer "Grief" + "Family" over generic "Adult-Drama"
3. **5–8 tags total** — skip categories that don't fit rather than padding with weak tags
4. **Multiple tags within a category** — allowed only when the title genuinely spans both
5. **Confidence calibration** — 7–8 for clear titles, 5–6 for ambiguous, 3–4 for vague synopses, 9–10 only for unambiguous rich synopses
6. **Reasoning specifics** — must name what was clear AND what was ambiguous

## Prompt validation (before Make wiring)

Validated on claude.ai with 3 test titles before touching Make:

| Test case | Title | Result | Confidence |
|---|---|---|---|
| Clear case | "The Ironworks" — 1970s Pittsburgh steel workers | 8 tags, correct categories | 9 |
| Vague case | "The Crossing" — "a woman makes a difficult choice" | 5 tags, appropriately cautious | 3 |
| Synonym trap | "Crystal Coast" — "heartwarming romantic comedy" | Mapped to Comforting + Uplifting + Playful, did NOT invent tags | 7 |

All three calibrated correctly. Prompt validated independently before infrastructure wiring.

## Key design decision: the Set Variable + Create JSON + HTTP pattern

This build's headline learning wasn't the tagger — it was discovering the definitive pattern for calling APIs with JSON bodies in Make.com.

**The problem:** Make's HTTP module auto-escapes content when you construct JSON manually in the body field. Synopses with quotes, newlines, or special characters produce `bad control character at position N` errors. More escaping makes it worse — Make's auto-escape and manual escaping stack unpredictably.

**The fix:**
1. Build prompt and user message in **Set Variable** modules (plain text, no JSON syntax)
2. Use Make's native **Create JSON** module to assemble the API body
3. HTTP module just pipes the Create JSON output — never constructs JSON manually

Make handles its own JSON escaping correctly. We never write JSON syntax ourselves. This pattern now goes into every future StreamMind agent.

## Results

- All 15 catalog titles processed end-to-end
- Tag Status filter prevents reprocessing on subsequent runs
- Confidence scores range from 3–9 (real calibration, not all 8s)
- Reasoning fields name specific ambiguities per title

## Problems solved during build

| Problem | Solution |
|---|---|
| JSON body escaping errors in Make HTTP module | Set Variable + Create JSON + HTTP pattern — never construct JSON manually |
| Claude wrapping output in markdown fences | Prompt-level fix ("Begin your response with the { character") |
| Airtable reprocessing tagged titles | Tag Status field filter: only fetch rows where Tag Status is empty |

## Stretch (future)

- Streamlit twin for interactive recruiter demo
- Expand taxonomy from 35 to ~60 tags as catalog grows
- Human-in-the-loop review: Tag Status flow Untagged → AI Tagged → Human Reviewed
- Tag co-occurrence learning for recommendation click-through correlation

## Related agents

- [Streaming #2 — Copy Generator](https://github.com/shreya-patel-PM/streammind-streaming2-copy-generator) — marketing copy variants from title briefs
- [Streaming #8 — A/B Analyzer](https://github.com/shreya-patel-PM/streammind-streaming8-ab-analyzer) — experiment analysis with structured recommendations
- [Streaming #13 — Monday Digest](https://github.com/shreya-patel-PM/streammind-streaming13-monday-digest) — weekly viewership analytics

## License

MIT
