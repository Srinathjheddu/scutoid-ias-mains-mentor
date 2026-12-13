---
name: pyq-drill
description: Runs a daily timed UPSC Mains PYQ drill for a student — picks the question (by paper, topic, weak area or prediction tier), sets the timer, evaluates the submitted answer via evaluate-answer, logs score and error tags to an optional Google Sheets tracker, schedules re-attempts, and produces weekly reviews and a mentor overview. Use for "/pyq-drill", "give me today's PYQ", "drill for my student", "weekly review", "how is a student progressing".
---

# PYQ drill

Works with or without a tracker. With a tracker (see `mains-style-guide/references/library-and-tracker.md`) it remembers scores, error tags and re-attempts across days; without one, it runs the drill and prints the row to keep.

## Modes

### A. Daily drill
1. **If a tracker is in use**, read the student's tab (last ~20 rows) for recent papers, scores, error tags and due re-attempts. Always read the tab list first — tab names are the user's choice.
2. **Pick the question**, in this priority:
   1. A re-attempt that is due (`Reattempt_Due` ≤ today and `Reattempt_Score` empty)
   2. A topic matching the student's most frequent error tag or weakest paper
   3. A `High` tier topic from the `Predictions` tab (if pyq-trends has been run)
   4. An unused question from the `Question_Bank` tab (made by `make-questions`) when relevant PYQs are exhausted
   5. Otherwise rotate papers: GS1 → GS2 → GS3 → GS4 → Optional → Essay brainstorm (one day a week)
   Source the question from `PYQ_DB` if present; otherwise fetch it from the official UPSC paper (or `pyq-trends/references/pyq-2026.md` for 2026) and, if a tracker exists, add it to `PYQ_DB`.
3. **Post the drill**: question, marks, word limit, time (7 min / 11 min / 15 min for a case study), and one line on what the question tests — **without** revealing the hidden demand (spotting it is part of the test).
4. **When the answer arrives** (typed or photo), run the `evaluate-answer` skill in full.
5. **Log** one row (columns as in evaluate-answer). Set `Reattempt_Due`:
   - Below average → +3 days · Qualifier → +7 days · Good → +21 days · Topper-level → none
6. On a re-attempt, write the new score into `Reattempt_Score` of the original row (no duplicate row) and comment on the delta.

### B. Weekly review
From the past 7 days (and the previous 7 for comparison) report:
- Drills done vs planned (target 6/week), average % of max, change vs previous week
- Hidden-demand catch rate (Y ÷ all non-NA)
- Top 3 recurring error tags with one targeted fix each
- Paper-wise performance table
- Next week's focus: 3 topics + which error tag to fix first
Update the student's `Dashboard` row (most frequent error tag + short note).

### C. Mentor overview
One table across all student tabs: drills this week, avg %, trend arrow, top error tag, and who needs a nudge (missed ≥ 2 days or trending down). Short — it's for nudging, not a report.

## Rules

- One question per day unless asked; consistency beats volume.
- Never show a model answer before the student submits. After evaluation, offer `/model-answer`.
- Realistic marks only (style guide calibration).
