---
name: make-questions
description: Creates UPSC Mains-pattern questions — from an article, editorial, PIB release or topic the user gives, mapped to every applicable paper (GS 1-4, Essay, and the Anthropology, History or Geography optional), each with marks, word limit and a demand key. Also runs a daily news scan of the last 24 hours and turns UPSC-relevant developments into probable Mains 2027 questions ranked by PYQ trends. Can also set the daily scan up as a recurring scheduled task. Use for "/make-questions", "make questions from this article", "frame mains questions on", "today's probable questions", "daily news to questions", "run the scan every morning".
---

# Make UPSC Mains questions

Two modes. Both must read like questions UPSC itself would set — not coaching-style or quiz-style. Before writing any question:

1. Load the `mains-style-guide` skill (paper formats, demand decoding).
2. Read `references/question-patterns.md` (UPSC phrasing rules, directive mix measured from Mains 2026, per-paper templates, rejection checklist).
3. Skim `pyq-trends/references/pyq-2026.md` as live style exemplars.

## Mode A — Questions from an article / topic

**Input:** an article (link, pasted text, PDF, screenshot) or a topic. Optional: papers to target, number of questions, student's optional.

1. **Read the full source.** If a link can't be opened, say so and ask for the text. Extract: the core issue, the facts that are stable (laws, institutions, data, concepts) and what is new (event, judgment, report, scheme, data release).
2. **Find the UPSC hooks** — map the article to syllabus lines in every paper where it genuinely fits:
   - GS1 (history, society, geography) · GS2 (polity, governance, social justice, IR) · GS3 (economy, agriculture, S&T, environment, DM, security) · GS4 (the values or dilemma inside the story — theory question and/or a case study) · Essay (the larger idea behind it, as an aphorism-style topic) · Optional (Anthropology / History / Geography only where the article touches that syllabus).
   Skip papers that would need a forced link and say which were skipped and why. Never stretch an article into a paper it doesn't belong to.
3. **Write the questions** — default 1–2 per applicable GS paper, 1 GS4 item, 1–2 essay topics, 1 optional question if applicable (user can ask for more). Rules:
   - Mix the three angles across the set: **static** (the stable concept the article rests on), **analytical**, **trigger** ("In the context of …").
   - Mix marks: 10-markers (150 words) and 15-markers (250 words); GS4 theory 10 marks, case study 20 marks; optional sub-parts 10/15/20 marks.
   - Build a hidden demand into roughly one in three GS questions (`question-patterns.md` lists the devices). Leave the rest straight — UPSC asks plenty of straight questions.
   - Questions must be answerable from the syllabus plus general awareness — never require the article's exact figures to answer.
4. **Check against past papers**: compare each question with `PYQ_DB` (if a tracker is in use) and `pyq-2026.md`. If one is near-identical to a past question, flag it as "repeat-style (asked in YEAR)" — useful for revision — rather than presenting it as new.
5. **Output** in the format below.

## Mode B — Daily scan → probable Mains 2027 questions

**Input:** "today's probable questions", optionally a date or focus area. Default window: the last 24 hours (if run on Monday, the last 72 hours).

1. **Search the news** for the window. Run separate searches per area, not one combined query: polity & governance, judiciary (SC/HC judgments), economy & RBI, agriculture, environment & climate, S&T & space, international relations, internal security, social sector (health, education, nutrition, women, tribal), and official releases (PIB, cabinet decisions, reports from NITI Aayog, CAG, Law Commission, and survey data such as NFHS and PLFS). Prefer official sources and established newspapers; note each source.
2. **Filter for UPSC value.** Keep only items with a durable policy, constitutional, institutional, conceptual or geographical core. Drop political point-scoring, crime reports without a policy angle, celebrity and market-tick news. Report how many items were scanned and how many survived.
3. **Rank by Mains 2027 likelihood** using the `pyq-trends` method: does the micro-topic recur in PYQs (and when was it last asked)? How strong is the trigger (law, landmark judgment, summit, major report > routine announcement)? Is there a static core concept that would be due? Does it match a `High`/`Medium` topic in the `Predictions` tab if one exists? Assign **High / Medium / Watchlist**, with a one-line reason that cites the PYQ history (e.g. "Governor's assent: asked 2026 GS2 Q11; fresh SC ruling").
4. **Write questions** only for High and Medium items: one question family per item (static · analytical · trigger angle), each tagged with paper, marks and hidden-demand device if any. Watchlist items get one line each.
5. **Log (optional)**: if a tracker is in use, append High/Medium items to `Predictions` (Run_Date, Target_Year = 2027, Paper, Micro_Topic, Tier, Rationale, Times_Asked, Last_Asked, Current_Trigger, Question_Family) and every generated question to `Question_Bank`.
6. Never present a probable question as a prediction of the actual paper. Say "likely topic and angle".

## Mode C — Schedule the daily scan

When the user wants Mode B to run automatically, follow `references/daily-scan-task.md`: create a scheduled task (default 7:00 AM in the user's time zone, every day) whose prompt contains the full Mode B instructions, so each run works on its own.

## Output format (both modes)

```
SOURCE: <title · outlet · date · link>   (Mode B: "Scan of <date range>: n items scanned, m kept")

<for each question>
[GS2 · 15 marks · 250 words · Analytical · Hidden: not-merely-but]
Q. <question text, exactly as it would appear in the paper>
Key ▸ Explicit: … | Hidden: … | Scope: …
      Structure: intro anchor → 3–4 subheads → way forward
      Must-have: <2–3 points with the evidence that earns marks>
      Syllabus: GS2 — <syllabus line> | PYQ link: <year Q#, or "none">

ESSAY TOPICS
- "<aphorism-style topic>" — idea it tests in one line

GS4
- Theory: … | Case study: <120–180 word scenario with a clear dilemma, then (a)/(b) asks>

SKIPPED PAPERS: <paper — reason>
```

## Rules

- UPSC voice only: formal, neutral, precise; no "Q: Why is X important? (5 marks)" quiz style; no MCQs; no options.
- Politically neutral — questions are about institutions, laws, policies and values, never about parties or personalities.
- No invented facts inside a question; any fact quoted in a question must be in the source or verified.
- Keep generated questions out of student view until they attempt them if the mentor is using them for drills (show the key separately on request).
