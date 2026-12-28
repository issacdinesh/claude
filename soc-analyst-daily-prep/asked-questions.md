# Asked Questions Log

Every weekday run appends its 5 quiz questions here (question text only,
under a dated heading) before generating a new quiz. New questions must
not duplicate anything already logged for the same topic. Keep entries
even after the topic rotates away — they matter again once the rotation
comes back around.

<!-- New entries are appended below this line, newest last. -->

## 2026-12-28 — SIEM / Microsoft Sentinel operations

1. A scheduled analytics rule runs every 5 minutes with a 5-minute lookback. Its log source regularly arrives about 10 minutes late, and you find matching events in the workspace that never raised an alert. What is the best fix?
2. A password-spray rule fires 40 alerts in an hour, all from one source IP, and creates 40 separate incidents. You want one incident for the analyst to work. What should you change?
3. An authorized penetration test will run from one known IP for the next five days. You want incidents involving that IP tagged and closed automatically, with this handling ending by itself afterwards. What is the simplest suitable option?
4. Verbose firewall allow logs dominate your Sentinel bill. They are rarely searched except during investigations, but firewall deny and threat logs feed several scheduled analytics rules. Which approach best controls cost without losing detections?
5. A domain controller detection rule has produced no alerts for three weeks. The rule is enabled and shows successful runs. What should you check first?

### Also asked this day (recovered from the original 10:00 UTC run, saved separately)

1. You need a Sentinel detection to fire as soon as possible after a break-glass account signs in. Which analytics rule type fits best?
2. A scheduled rule runs every 5 minutes with a 5-minute lookback, but its log source arrives about 8 minutes late and detections are being missed. What is the best fix?
3. Your SOC wants every new low-severity incident from one analytics rule tagged and assigned to the Tier 1 queue, with no external systems involved. What should you use?
4. What is the main operational benefit of configuring entity mapping on an analytics rule?
5. A port-scan rule generates 200 incidents a day, nearly all from two authorized vulnerability scanners. What is the best tuning approach?
