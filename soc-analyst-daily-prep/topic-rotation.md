# Quiz Topic Rotation

The daily workflow (`.github/workflows/soc-analyst-daily.yml`) rotates
through these 8 topics, one per weekday run, wrapping back to the top
after topic 8:

1. SIEM / Microsoft Sentinel operations
2. KQL (Kusto Query Language)
3. Windows event log analysis
4. Incident response (NIST SP 800-61)
5. Networking / packet analysis
6. Phishing / email analysis
7. MITRE ATT&CK
8. EDR concepts

## State

`next_topic_index: 0`

(0-indexed into the list above, wrapping mod 8. The workflow reads this
value, uses that topic for today's quiz, then updates this file to
`(index + 1) % 8` and commits the change.)

## Last run

- Date: (not yet run)
- Topic used: (none yet — first scheduled run will start at index 0, "SIEM / Microsoft Sentinel operations")
