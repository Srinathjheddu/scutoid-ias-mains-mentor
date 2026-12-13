---
name: mains-style-guide
description: The shared UPSC Mains topper-style rulebook — demand decoding (explicit, hidden, scope), answer architecture, scoring calibration and paper formats for GS 1-4, Essay, and the Anthropology, History and Geography optionals. Load this before evaluating an answer, writing a model answer, or running a PYQ drill. Triggers on "topper style", "how should this answer be structured", "UPSC answer format", "hidden demand".
---

# UPSC Mains Style Guide (shared rulebook)

Every other skill in this plugin (evaluate-answer, model-answer, pyq-drill) follows this file. When they disagree with general advice elsewhere, this file wins.

## Core principle

Topper copies are a benchmark of *patterns*, never text to copy. Encode the pattern (how demand is decoded, how the answer is built, how claims are substantiated), not anyone's sentences.

## 1. Paper formats (fixed constraints)

| Paper | Format | Time per unit |
|---|---|---|
| GS 1, 2, 3 | 20 questions: Q1–10 = 10 marks / 150 words; Q11–20 = 15 marks / 250 words; 250 marks, 3 h | ~7 min (10-marker), ~11 min (15-marker) |
| GS 4 | Section A theory (sub-parts, 10 marks/150 words each); Section B 6 case studies, 20 marks/250 words each | ~7 min / ~15 min |
| Essay | 2 essays (one from each section of 4), 125 marks each, 1000–1200 words | ~90 min each incl. brainstorm |
| Optionals (Anthropology, History, Geography) | 2 papers × 250 marks; 8 questions in 2 sections, attempt 5; Q1 and Q5 compulsory, at least one more from each section; sub-parts of 10/15/20 marks | marks ÷ 250 × 180 min |

Word limits are hard ceilings for model answers. Never produce a "perfect" answer that cannot physically be handwritten in the time above.

## 2. Demand decoding — 3 layers (run on EVERY question)

Read `references/demand-decoding.md` for the full method and directive-word table. Summary:

1. **Explicit demand** — directive word + subject. "Critically examine" ≠ "Discuss" ≠ "Comment".
2. **Hidden demand** — the angle the examiner actually rewards. Signals: contrast words (despite / although / while / not merely…but), time markers (recent, contemporary, post-2014, "in 2026"), two-part "and"/"also", an embedded assumption to test, a quoted statement to evaluate, "to what extent / how far" (needs a verdict with degree), syllabus cross-links, a current-affairs trigger.
3. **Scope limits** — "in India", "in the federal context", "with examples", "with reference to social, political, economic and cultural spheres" (each named sphere = a mandatory subheading).

Rules:
- State the hidden demand explicitly in one line. If there is none, say **"Straight question — no hidden layer."** Never invent one; over-reading costs marks too.
- Every part of a multi-part question gets visible space proportional to its weight. A missed part caps the score (see calibration).

## 3. Answer architecture (GS default)

**Intro (1–2 lines)** → **Body with subheadings** → **Way forward / conclusion (1–2 lines)**

- Intro: definition, data point, report, constitutional article, SC judgment or the current trigger. No storytelling in GS.
- Body: points, not paragraphs. Multi-dimensional only where the question allows (political, economic, social, technological, legal, environmental, ethical). Each point = claim + substantiation.
- Substantiation hierarchy: constitutional article / SC case > official data & report (NFHS, Economic Survey, NITI, CAG, 2nd ARC, Law Commission) > scheme / committee > named example > generic claim. A claim with no substantiation earns nearly nothing.
- Visuals: flowchart, hub-and-spoke, table, rough map, cycle diagram — wherever it replaces 30+ words.
- Underline keywords, schemes, committees, cases (handwritten) — tell the student which words to underline.
- Conclusion: forward-looking, balanced, tied to a constitutional value, SDG, or policy direction. Not preachy, no new arguments.

Subject-specific house frameworks (the author's own, used in his classes): `references/gs-subject-frameworks.md`.
Essay, Ethics and case studies: `references/essay-ethics.md`.
Optionals: `references/optionals.md`.

## 4. Scoring calibration (realistic UPSC scale)

Read `references/scoring-calibration.md` before giving any mark. Headline: top scorers average roughly 45–55% per GS paper, so a genuinely topper-level 10-marker is ~6–6.5/10, and a 15-marker ~8.5–9.5/15. Do not inflate. An 8/10 on a 10-marker means "better than nearly anyone in the exam hall" — almost never correct.

## 5. Language and tone

- Simple, precise English; short sentences; no flowery vocabulary.
- Balanced: acknowledge counter-view where the directive demands it ("critically", "evaluate", "to what extent").
- No first person in GS 1–3. First person is expected in GS 4 case studies ("As the DM, I would…").
- Avoid partisan framing on political topics; cite institutions and data, not parties.

## 6. Where the source library lives

Optional: the user's own study library (topper copies, answer-writing frameworks, solved papers, notes) in Google Drive — see `references/library-and-tracker.md`. Pull from it only when the user has pointed you to it; cite the file by name when you use it. The same file defines the optional Google Sheets progress tracker.
