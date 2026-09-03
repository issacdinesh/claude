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

Both parts land together in a new GitHub issue each run.

## How it works

- `.github/workflows/soc-analyst-daily.yml` runs on a weekday cron
  schedule (12:00 UTC, i.e. ~7-8am US Eastern) via
  [`anthropics/claude-code-action`](https://github.com/anthropics/claude-code-action),
  and can also be triggered manually from the Actions tab
  ("Run workflow").
- `soc-analyst-daily-prep/topic-rotation.md` tracks which of the 8
  topics runs next.
- `soc-analyst-daily-prep/asked-questions.md` logs every question
  that's been asked, so the quiz generator can avoid repeats.
- The workflow commits its updates to these two files back to the
  branch on every run, and opens one new issue with the quiz and job
  scan results.

## One-time setup

1. Add an `ANTHROPIC_API_KEY` secret to this repository (Settings →
   Secrets and variables → Actions) — the workflow needs it to call
   Claude.
2. GitHub only fires `schedule` triggers from the repository's
   **default branch**. If this branch isn't already the default,
   merge it (or ask for a PR) so the schedule actually starts running.
3. Optionally use the "Run workflow" button on the
   `SOC Analyst Daily Quiz & Job Scan` workflow in the Actions tab to
   trigger a run immediately instead of waiting for the next weekday
   morning.
