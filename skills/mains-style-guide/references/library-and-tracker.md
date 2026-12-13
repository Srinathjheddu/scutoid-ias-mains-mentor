# Optional: your study library and progress tracker

Both are optional. Every skill works without them; they add personal benchmarks and progress tracking.

## Study library (Google Drive)

If the user keeps study material in Google Drive — topper copies, answer-writing frameworks, solved papers, value-addition notes, current-affairs compilations — they can point you to a folder once per conversation ("my library is in this Drive folder: <link>").

- Use the Google Drive connector: search inside that folder by topic (`'<folderId>' in ancestors and title contains '<topic>'`), then read only the relevant file.
- Large PDFs may return only their first pages; read selectively and say so.
- Use material for ideas and benchmarks; never copy text into answers. Cite the file by name.
- Never search the user's wider Drive without being asked.

## Progress tracker (Google Sheets)

Used by evaluate-answer (logging), pyq-drill (drills, re-attempts, reviews) and pyq-trends (PYQ database, predictions).

**Finding it:** ask the user for the tracker link, or — with their permission — search their Drive for a spreadsheet titled `UPSC Mains Mentor — Student Tracker`.

**Creating it (only after the user agrees):** create a spreadsheet with that title and these tabs:

| Tab | Columns (row 1) |
|---|---|
| `Dashboard` | Student, Optional, Drills done, Avg % of max, Last 7 drills avg %, Hidden-demand catch rate, Most frequent error tag, Notes |
| one tab per student, named as the user chooses | Date, Paper, Q_ID, Question, Marks, Words_Written, Time_Min, Explicit_Demand (Y/P/N), Hidden_Demand (Y/P/N/NA), Score, Max, Band, Error_Tags, Strongest_Point, Fix_Next, Reattempt_Due, Reattempt_Score, Notes |
| `PYQ_DB` | Year, Paper, QNo, Marks, Words, Question, Directive, Syllabus_Topic, Micro_Topic, Static_Dynamic, Trigger_Event, Hidden_Demand, Hidden_Type, Theme_Tags, Prediction_Hit, Source |
| `Question_Bank` | Date, Source, Paper, Marks, Words, Question, Angle (static/analytical/trigger), Hidden_Device, Tier, Key, Used_In_Drill |
| `Predictions` | Run_Date, Target_Year, Paper, Micro_Topic, Tier, Rationale, Times_Asked_2013-26, Last_Asked, Current_Trigger, Question_Family, Outcome, Notes |

Seed `PYQ_DB` with the Mains 2026 questions from `pyq-trends/references/pyq-2026.md` when creating it.

**Privacy:** the tracker holds student names (or nicknames) and their scores in the user's own Google account. Nothing is sent anywhere else. Suggest first names or nicknames rather than full names.

If the Sheets connector is unavailable, print the row(s) so the user can paste them.
