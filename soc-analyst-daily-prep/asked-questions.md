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

## 2026-12-29 — KQL (Kusto Query Language)

1. You are hunting for the whole word "mimikatz" in ProcessCommandLine across 30 days of DeviceProcessEvents, and the query is timing out. Which filter is the best choice?
2. You join failed sign-ins (left) to successful sign-ins (right) on IPAddress using | join (Successes) on IPAddress, with no kind specified. Some failed sign-ins that share an IP address are missing from the results. Why?
3. DeviceInfo holds many records per device. You need the single most recent full record for each device. Which query does this?
4. You want to detect password spraying in SigninLogs: one IP address failing against many different accounts. After filtering to ResultType == "50126" (invalid username or password), which aggregation fits best?
5. Today holds processes seen in the last day, and Baseline holds processes seen in the previous 14 days. You want only the processes that are new today. Which join completes Today | join kind=____ Baseline on SHA256?

## 2026-12-30 — Windows event log analysis

1. A workstation logs Event ID 4624 with Logon Type 9, logon process "seclogo" and authentication package Negotiate. No administrator was using runas at the time. What does this most likely indicate?
2. On a domain controller, one standard user account generates 45 Event ID 4769 entries in two minutes. Each is for a different service account, with Ticket Encryption Type 0x17. Which attack best fits?
3. You are investigating suspicious PowerShell on a server. Event ID 4688 records powershell.exe starting, but the Process Command Line field is empty on every event. What should you change so future events include it?
4. A server records hundreds of Event ID 4625 entries from one source IP. Each uses a different username, and nearly all show Sub Status 0xC0000064. What does this tell you?
5. On a file server you see, within seconds: Event ID 4624 Logon Type 3 from a workstation, Event ID 5145 showing an .exe written to ADMIN$, then Event ID 7045 for a new service running that file. What is the best interpretation?

## 2026-12-31 — Incident response (NIST SP 800-61)

1. EDR shows ransomware actively encrypting files on one workstation, and the same host is opening SMB sessions to two file servers. What should you do first?
2. NIST SP 800-61 Rev. 3 (April 2025) replaced Rev. 2. How does it change the way incident response is framed?
3. A phished user's Microsoft 365 account is being used by an attacker. The help desk has reset the password, but the attacker still appears active in the mailbox. What was most likely missed?
4. You must collect evidence from a running, compromised server before it is rebuilt. Following the order of volatility, which sequence is best?
5. Four incidents are open. Weighing functional impact, information impact and recoverability, which should be handled first?

## 2027-01-01 — Networking / packet analysis

1. In a packet capture, one external host sends a SYN to TCP 443 on your server. The server replies SYN/ACK, and the external host immediately sends RST. The same host repeats this against many other ports. What does the exchange on 443 tell you?
2. A workstation makes a small HTTPS connection to the same rarely seen domain about every 60 seconds, day and night, with slight timing variation and nearly identical sizes. What is the best interpretation and next step?
3. DNS logs show one host sending thousands of TXT queries an hour. Each has a long, random-looking, unique subdomain, and all sit under the same parent domain. What is most likely happening?
4. Several workstations on one subnet suddenly update their ARP entry for the default gateway to a new MAC address. That MAC belongs to another workstation, which is sending repeated unsolicited ARP replies. What is the best conclusion?
5. You capture a TLS 1.3 session with no decryption available and no Encrypted Client Hello in use. Which information can you still get from the packets?
