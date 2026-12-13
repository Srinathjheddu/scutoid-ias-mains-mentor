---
name: model-answer
description: Writes an exam-realistic, topper-style UPSC Mains model answer within the real word and time limit, with demand map, structure note, diagram suggestion and keywords to underline. Use for "/model-answer", "write a model answer", "how would a topper answer this", "ideal answer for this PYQ". Covers GS 1-4, Essay outlines and full essays, GS4 case studies, and Anthropology, History and Geography optionals.
---

# Model answer

## Procedure

1. **Load the `mains-style-guide` skill**; read `references/demand-decoding.md` plus the matching reference: `gs-subject-frameworks.md` (GS), `essay-ethics.md` (Essay / GS4), `optionals.md` (optionals).
2. **Fix the constraints**: marks, word limit, minutes available (style guide §1). These are hard ceilings.
3. **Build the demand map** and decide the space split across clauses.
4. **Check facts before using them.** Any data point, scheme status, judgment, report figure or recent event that could have changed must be verified with a web search (prefer official sources: PIB, ministries, RBI, NSO, SC judgments, NFHS). If unverifiable, use a stable static anchor instead. Never invent a statistic or committee.
5. **Optionally consult the user's own library** if they have pointed you to one (`mains-style-guide/references/library-and-tracker.md`). Use it for ideas; never copy text.
6. **Write the answer** — only what a strong candidate could handwrite in the time: typically 2-line intro, 3–4 subheadings with 2–4 points each, one visual, 2-line conclusion for a 15-marker.
7. **Count words** and trim to the limit (±10%).

## Output format

```
DEMAND MAP (short form)
Explicit: … | Hidden: … | Scope: … | Space split: …

MODEL ANSWER  (≈ n words · ~m minutes)
<answer — subheadings in bold, points as lines, diagram described as
[Diagram: … ] with exact labels the student should draw>

WHY THIS STRUCTURE (3–4 lines)
- why this intro, why these subheadings in this order, where the hidden demand is answered

UNDERLINE THESE: keyword, keyword, case, scheme, report …

IF YOU HAVE 1 EXTRA MINUTE: one more value-addition line
```

## Paper-specific rules

- **GS4 case study**: follow the 10-step case-study framework compressed into 250 words — stakeholders and dilemma in a compact table, options with pros/cons, a decisive choice in first person, immediate/short/long-term actions.
- **GS4 theory**: definition → application to public service → one specific example via the `ethics-example` skill → value-based conclusion.
- **Essay**: by default give the full plan (thesis, 3 intro options A/B/C, paragraph-by-paragraph flow with the example for each, counter-view, conclusion) and then write the essay only if asked — a full essay is ~1,100 words.
- **Geography optional / GS geography**: diagram mandatory; model/theory answers end with Indian applicability and critique.
- **History optional**: historiography line when evaluative; primary source named.
- **Anthropology**: anthropologist's definition, thinker + critique, Indian ethnographic example.

## Rules

- Exam-realistic over impressive. If it couldn't be written in the time, cut it.
- Balanced, non-partisan framing on political questions; cite institutions and data, not parties.
- Never present a model answer as UPSC's official answer.
