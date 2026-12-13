# Daily scan as a scheduled task

Use this when the user asks to run the daily scan automatically ("every morning", "schedule it", "daily at 7").

## Setting it up

1. Use the session's scheduling tools (search for them with ToolSearch if they are deferred). Call it a "scheduled task" when talking to the user. Never use in-session cron tools — they die when the session ends.
2. Ask only what is missing: time (default 7:00 AM in the user's time zone), days (default every day), and whether results should be logged to a tracker Sheet (give its link) or only sent as a summary.
3. Schedule in the user's own time zone (e.g. `CRON_TZ=Asia/Kolkata`). Apply the scheduling tool's own guidance on minute jitter.
4. The task's runs start fresh with no memory of this chat, so put everything the run needs in its prompt (template below). The run does not need the user's computer.
5. Turn on push notifications if offered; email only if the user asks.
6. Confirm in one or two lines: name, time, what each run does, where results go, and the approval setting the task received.

## Prompt template for the task

```
Run the UPSC Mains daily news scan for <date window: the last 24 hours; on Mondays the last 72 hours>.

If the make-questions skill (from the UPSC Mains mentor plugin) is available, load it and follow its Mode B exactly. Otherwise:
1. Search the news window separately for: polity & governance, Supreme Court / High Court judgments, economy & RBI, agriculture, environment & climate, science, technology & space, international relations, internal security, social sector (health, education, nutrition, women, tribal), and official releases (PIB, cabinet decisions, NITI Aayog, CAG, Law Commission, national surveys). Prefer official sources and established newspapers.
2. Keep only items with a durable policy, constitutional, institutional, conceptual or geographical core; drop political point-scoring and routine news. Report "n scanned, m kept".
3. Rank kept items High / Medium / Watchlist for UPSC Mains <target year> by: past Mains questions on the micro-topic (2013 onwards; when last asked), strength of the trigger, static core concept due, cross-paper links. Give a one-line reason citing the PYQ history.
4. For each High and Medium item write a question family in UPSC voice — static, analytical, trigger angle — each tagged with paper (GS1–4 / Essay / optional where applicable), marks (10/15; GS4 case 20; essay topic as an aphorism) and word limit (150/250), plus a short key (explicit demand, hidden demand, scope, 2–3 must-have points).
5. Rules: questions about institutions, laws, policies and values — never about parties or personalities; no facts that are not in the sources; never claim a question will appear in the exam.
<if a tracker is used:> 6. Append High/Medium items to the "Predictions" tab and every question to the "Question_Bank" tab of the Google Sheet <sheet link or id>, using the existing column headers in row 1 (read them first). If the Sheet can't be reached, include the rows in the summary instead.
7. Finish with a short summary: top 3 High items with their best question, counts by tier and paper, and sources.
```
