---
name: pyq-trends
description: Builds and maintains a tagged UPSC Mains PYQ database (GS 2013-2026, plus optionals), analyses recurrence, recency gaps, directive and hidden-demand patterns, and produces back-tested, likelihood-tiered topic predictions for the next Mains (2027) — never exact-question claims. Also audits a prediction document against the actual paper. Use for "/pyq-trends", "PYQ pattern", "predict topics for 2027", "which topics are due", "how many questions came from my doc", "hidden demand percentage".
---

# PYQ pattern & prediction

Database: the `PYQ_DB` tab of the user's tracker Sheet (setup in `mains-style-guide/references/library-and-tracker.md`); predictions go to its `Predictions` tab. Without a Sheet, build the database as a CSV in the workspace and hand it over. Seed: `references/pyq-2026.md` (all Mains 2026 GS questions). Method and lessons from a real prediction audit: `references/method.md` — read it first.

## Modes

### 1. Build / extend the database
Goal: GS1–GS4 for 2013–2026 (14 years ≈ 1,100 items), then optionals on request.
- Work **one year at a time**, newest first (2025, 2024, …). Source order: official UPSC question paper PDF (upsc.gov.in) → reputable compilations (Vajiram, Drishti, InsightsIAS, PW OnlyIAS) for text checking. Record the source per row.
- Fill every column: Year | Paper | QNo | Marks | Words | Question | Directive | Syllabus_Topic | Micro_Topic | Static_Dynamic | Trigger_Event | Hidden_Demand (Y/N) | Hidden_Type | Theme_Tags | Prediction_Hit | Source. Tag 2026 rows too (they are seeded without topic tags).
- Use the syllabus taxonomy in `references/method.md` so micro-topics are consistent across years.
- Append in batches (one paper-year per call) and report progress (e.g., "2025 GS2 done — 20 rows").
- Before stopping, tell the user which years remain. Never claim the database is complete when it isn't.

### 2. Pattern report
Once ≥ 5 years are tagged, compute from the sheet (pull the data and calculate in code, not by eye):
- Topic frequency by micro-topic and paper; years since last asked
- Static vs dynamic share by paper and year
- Directive-word mix over time
- **Hidden-demand share** — the measured replacement for the "70%" folklore number, by paper
- Trigger lag: months between a news event and the question
- Repeat-with-rephrase clusters (same theme, different wording)

### 3. Prediction (target: Mains 2027)
Score each micro-topic (see `references/method.md` for the formula) and tier it:
- **High** — recurring theme + strong trigger in the last 12–18 months
- **Medium** — recurring theme, no fresh trigger, or 'due' by recency gap
- **Watchlist** — new trigger, no PYQ history
For every High/Medium topic write a **question family** of 3 angles: static/definitional · analytical · current-trigger. Cap at ~40 High topics across GS1–3. Write to the `Predictions` tab with the rationale.
Current-trigger inputs: web search over the last 12–18 months (PIB, ministries, SC judgments, summits, major reports), plus any current-affairs notes or prediction document the user shares.

### 4. Back-test (mandatory before trusting predictions)
Re-run the scoring using only data up to year Y−1 and compare with year Y, for Y = 2024, 2025, 2026. Report recall (share of actual questions whose micro-topic was High/Medium) and precision (share of High predictions that appeared). If High-tier recall is below ~30% at topic level (roughly what a broad 579-question coaching set achieved in 2026 — see `references/method.md`), say so plainly and adjust weights.

### 5. Audit a prediction document
Given a prediction doc and an actual paper: label each actual question Direct / Theme / Miss, compute recall and precision, and diagnose the misses by type (static, named institution/scheme, current trigger, cross-paper). Report a summary table (counts and shares), paper-wise breakdown, a hit list and a miss list with the diagnosis.

## Rules

- Predict topics and angles with likelihood tiers, never "this question will come".
- Show the numbers behind every claim (counts, years, triggers).
- Keep political topics neutral — tag institutions, laws and events, not parties.
