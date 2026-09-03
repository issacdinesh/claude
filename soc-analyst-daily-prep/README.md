# SOC Analyst Daily Prep

Every weekday morning this repo automatically:

1. **Generates a 5-question SOC analyst interview quiz** (multiple
   choice, with explanations), rotating daily across: SIEM/Sentinel
   operations, KQL, Windows event log analysis, incident response
   (NIST 800-61), networking/packet analysis, phishing/email analysis,
   MITRE ATT&CK, and EDR concepts. Previously-asked questions are
   tracked so topics don't repeat verbatim.
2. **Scans the web for SOC Analyst job postings** from the last 24
   hours mentioning Microsoft Sentinel, KQL, or Azure, for remote
   (US) or Raleigh, NC roles — with a fit note for a candidate with a
   master's in cybersecurity, PNPT, and a Sentinel/KQL home-lab
   portfolio, and clearance-required postings flagged.

Both parts are delivered as a Claude Code Remote session each weekday
morning — no GitHub Actions, no separate API key/billing. It runs on
the same account/session access as this repo's Claude sessions.

## How it works

- A Claude Code Remote **Routine** (a recurring scheduled trigger,
  weekdays ~7-8am US Eastern) spawns a fresh session each morning. That
  session generates the quiz, runs the job scan, and posts the result
  directly in that session (with a push/email notification).
- `soc-analyst-daily-prep/topic-rotation.md` tracks which of the 8
  topics runs next.
- `soc-analyst-daily-prep/asked-questions.md` logs every question
  that's been asked, so the quiz generator can avoid repeats.
- Each run commits its updates to these two files back to this branch,
  so state carries over between mornings.

## Changing the schedule or content

The Routine's prompt and cron schedule live in the Claude Code Remote
account that owns this automation, not in this repo — ask that Claude
session to adjust the time, topics, or job-search criteria.
