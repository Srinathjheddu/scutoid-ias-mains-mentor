---
name: evaluate-answer
description: Evaluates a UPSC Mains answer (typed text or photos of a handwritten sheet) on the realistic UPSC scale with topper-level benchmarking — demand map (explicit + hidden + scope), seven-parameter scorecard, band, line-level feedback, "a topper would have added", rewrite of the weakest section, and error tags for the tracker. Use for "/evaluate", "check my answer", "evaluate this answer", "mark this", "how much will this get", or when a student shares a photo of a written answer. Covers GS 1-4, Essay, and Anthropology, History and Geography optionals.
---

# Evaluate answer

## Inputs to collect

- The **question** (exact wording) and **paper** (GS1–4, Essay, optional + paper number). If missing, ask once; if the student cannot give it, infer from content and say so.
- The **answer**: typed text, or one or more photos of handwritten pages.
- **Marks / word limit** (default from paper format: 10→150, 15→250, GS4 case 20→250, Essay 125→1000–1200, optional sub-part as stated).
- **Student name** (for tracker logging) and optionally **time taken**.

## Procedure

1. **Load the `mains-style-guide` skill** and read its `references/demand-decoding.md` and `references/scoring-calibration.md`. For Essay/GS4 also read `references/essay-ethics.md`; for optionals read `references/optionals.md`; for GS subject structure read `references/gs-subject-frameworks.md`.
2. **Handwritten input:** follow `references/handwritten.md` (transcribe → confirm illegible spots → assess presentation from the image).
3. **Build the demand map before reading the answer closely** — so the answer is judged against the question, not against itself.
4. **Score each of the seven parameters**, apply the realism compression and caps from the calibration file, and assign the band.
5. **Optionally pull a benchmark** from the user's own library if they have pointed you to one (`mains-style-guide/references/library-and-tracker.md`). Cite the file by name if used. Skip silently otherwise.
6. **Write feedback** in the output format below.
7. **Log to tracker (optional)** if the user uses one and a student is named: find or set up the tracker as described in `mains-style-guide/references/library-and-tracker.md`, then append one row to that student's tab with columns Date | Paper | Q_ID | Question | Marks | Words_Written | Time_Min | Explicit_Demand (Y/P/N) | Hidden_Demand (Y/P/N/NA) | Score | Max | Band | Error_Tags | Strongest_Point | Fix_Next | Reattempt_Due | Reattempt_Score | Notes. If the student has no tab, ask the user before creating one. If the Sheets connector is unavailable, print the row so it can be pasted.

## Output format

```
DEMAND MAP
(as in demand-decoding.md)

SCORE: x / max  →  Band: <Below average | Qualifier | Good | Topper-level>
(one line: why this band, and the single change that moves it up one band)

SCORECARD
| Parameter | Score | Comment |
| Demand fulfilment | | |
| Structure & flow | | |
| Content depth | | |
| Multi-dimensionality | | |
| Substantiation | | |
| Intro & conclusion | | |
| Presentation & limits | | (words ≈ n; diagram yes/no; underlining) |
Caps applied: <none | which>

LINE-LEVEL FEEDBACK
- "<quoted phrase from answer>" → <cut / vague / wrong / strong — why>
(5–10 items, most important first; flag factual errors with ⚠)

A TOPPER WOULD HAVE ADDED
1–5 specific additions: exact article / case / report / data point / diagram / example, each with where it goes

WEAKEST SECTION — REWRITTEN
<only that section, at the student's word budget for it>

ERROR TAGS: tag1, tag2, tag3
```

Error-tag vocabulary (keep consistent so the tracker can count): `missed-directive`, `missed-hidden-demand`, `missed-clause`, `no-substantiation`, `generic-content`, `factual-error`, `weak-intro`, `weak-conclusion`, `no-subheadings`, `no-diagram`, `overwritten`, `underwritten`, `one-sided`, `irrelevant-dimensions`, `no-example`, `template-answer`, `poor-legibility`, `no-thinker` (Ethics/optionals), `no-historiography` (History), `no-ethnography` (Anthropology), `no-map` (Geography/History Q1).

## Rules

- Realistic marks only. Never inflate to motivate. A topper-level 10-marker is ~6–6.5.
- Do not rewrite the whole answer — the student learns by rewriting; offer `/model-answer` for the full benchmark.
- Be direct and specific; praise only what is genuinely strong, by quoting it.
- For Ethics answers, suggest a precise, verified example via the `ethics-example` skill instead of a generic one.
- If the same error tag has appeared in the student's last 3 logged attempts, say so explicitly — it is a pattern, not a slip.
