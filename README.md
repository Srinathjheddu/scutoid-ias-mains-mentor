# Scutoid IAS Mains Mentor

A Claude plugin for UPSC Civil Services **Mains** aspirants and mentors. It evaluates answers the way a strict examiner would, shows what a topper would have written, drills previous-year questions (PYQs) daily, and predicts likely topics for the next Mains with a method that is tested against past papers before you trust it.

Covers **GS 1–4, Essay**, and the **Anthropology, History and Geography** optionals. Mains only — a Prelims plugin is planned separately.

## What's inside

| Skill | Try saying | What it does |
|---|---|---|
| `evaluate-answer` | "/evaluate", "check my answer", or send a photo of a handwritten sheet | Reads typed or handwritten answers, maps the **explicit, hidden and scope demands** of the question, scores on a realistic UPSC scale, gives a 7-parameter scorecard, line-level feedback, what a topper would have added, and rewrites only the weakest section |
| `model-answer` | "/model-answer", "how would a topper answer this?" | Exam-realistic answer within the real word and time limit, with structure notes and keywords to underline |
| `ethics-example` | "/ethics-example integrity in procurement" | Topic-matched, fact-checked real-life examples for GS4 and Essay — from your own collection if you share one |
| `pyq-drill` | "/pyq-drill", "weekly review" | Daily timed PYQ → evaluation → optional tracker log → spaced re-attempts → weekly review and mentor overview |
| `make-questions` | "/make-questions" + an article link, "today's probable questions" | Turns any article or topic into UPSC-pattern questions for every paper it genuinely fits (GS 1–4, Essay, optional) with a demand key; or scans the last day's news and ranks probable Mains 2027 questions by PYQ trends — and can schedule that scan to run every morning |
| `pyq-trends` | "/pyq-trends", "predict topics for 2027" | Builds a tagged PYQ database (2013–2026), reports patterns (including the real share of questions with a hidden demand), produces likelihood-tiered topic predictions with question families, back-tests them, and audits prediction documents |
| `mains-style-guide` | loaded automatically | The shared rulebook: paper formats, 3-layer demand decoding, house answer frameworks for every GS subject, Essay and case-study frameworks, optional-subject standards, scoring calibration |

## Design principles

- **Realistic marks.** Top scorers average roughly 45–55% per GS paper, so a topper-level 10-marker is ~6–6.5. The plugin never inflates scores.
- **Hidden demand first.** Every question is decoded for what it asks, what it really rewards, and its scope — and the plugin says "straight question" when there is no hidden layer instead of inventing one.
- **Exam-realistic model answers.** Only what can be handwritten in 7 or 11 minutes.
- **Prediction with honesty.** Topics and angles in likelihood tiers, never "this question will come", with recall and precision reported against past years.

## Install

In Claude Code:

```
/plugin marketplace add Srinathjheddu/scutoid-ias-mains-mentor
/plugin install scutoid-ias-mains-mentor@scutoid-ias
```

## What it connects to and what it sends

- **Web search** — to verify facts, current data and examples, fetch official UPSC question papers, and (in `make-questions`) read articles you give it or scan the last day's news.
- **Google Drive (optional, only if you point it to a folder)** — to read your own study material for benchmarks.
- **Google Sheets (optional, only after you agree)** — to create and update a progress tracker in your own Google account. It stores the student names or nicknames you choose, scores, error tags and the PYQ database.

The plugin contains no scripts, hooks or servers, sends no data to any service other than the connectors above, and stores nothing outside your own Google account. Use first names or nicknames for students.

## Privacy

See the [Privacy Policy](PRIVACY.md). In short: the author receives no data; anything the plugin saves stays in your own Google account.

## Customise

The marking scale lives in `skills/mains-style-guide/references/scoring-calibration.md`. Mentors can tune the band ranges after checking a few answers whose real marks are known.

## Licence

MIT © 2026 Srinath Jheddu. Not affiliated with or endorsed by the Union Public Service Commission.
