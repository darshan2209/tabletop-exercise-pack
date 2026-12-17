# Decision Log

> **Designed exercise.** Nordspree Logistics GmbH is fictional. Part A is a blank template. Part B is the filled log from the **example run with peers** documented in `../after-action/example-after-action-report.md`. It is not a record of a real incident and not client work.

## Part A: Blank template

Exercise name: ______________________  Date: ______________________
Facilitator: ______________________  Scribe: ______________________
Scenario start (T+0): ______________________

| # | Scenario time | Decision or open question | Decided by (role) | Owner for action | Due / next update | Dissent or notes |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |
| 6 | | | | | | |
| 7 | | | | | | |
| 8 | | | | | | |
| 9 | | | | | | |
| 10 | | | | | | |

Open questions carried to the debrief:

| # | Question | Who could answer it in a real incident | Logged at |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

## Part B: Filled example-run version

Example run: peer run of this pack, 10 December 2026, 90 minutes, seven players plus facilitator. Participants are identified by role only. Scenario: ransomware discovered Monday 08:47 at fictional Nordspree Logistics GmbH (50 staff, turnover EUR 6.2 million).

| # | Scenario time | Decision or open question | Decided by (role) | Owner for action | Due / next update | Dissent or notes |
|---|---|---|---|---|---|---|
| 1 | T+0, 08:47 | Treat encrypted FS01 shares as a suspected ransomware incident, not an IT fault. Start this log | Managing Director, on IT Lead's advice | IT Lead | Immediate | None |
| 2 | T+4 | Isolate FS01 from the network. Accept that dispatch planning stops while isolated | Managing Director | IT Lead | Done in scenario at T+6 | Operations Lead noted dispatch impact, agreed isolation came first |
| 3 | T+7 | Contact MSP as high priority, request remote engineer before the contracted on-site window | IT Lead | IT Lead | MSP acknowledged, engineer in about 2 hours | Contract response target is 4 hours; group noted the gap |
| 4 | T+11 | Staff holding line: "IT problem with the file server, do not try to open or copy affected files, use Teams and email as normal" | Managing Director | HR / Office Lead | Sent in scenario at T+18 | Group decided not to use the word ransomware with all staff yet |
| 5 | T+15, 09:02 | No decision to pay the EUR 185,000 ransom, and no contact with the attackers. Revisit only with insurer and legal input | Managing Director | Managing Director | Revisit after insurer call | Finance Lead asked about payment as a recovery option; recorded, not acted on |
| 6 | T+22 | Preserve FS01 and logs. No rebuild or wipe. Photograph the ransom note screen and record file names and times | Managing Director | IT Lead | Immediate | None |
| 7 | T+30, 09:17 | Tell Alpen Retail Group that a systems incident has disrupted dispatch confirmation, deliveries today are being re-planned by phone, next update by 10:30. No recovery time promised | Managing Director | Customer / Communications Lead | Update due 10:30 scenario time | Operations Lead wanted to promise normal service Tuesday; not agreed, because backup status was unknown |
| 8 | T+36 | Journalist receives a short holding reply from the single spokesperson: aware of a systems incident, investigating, no comment on unverified claims. No other staff to comment | Managing Director | Customer / Communications Lead | Within the journalist's 2-hour window | Leak claim logged as unverified |
| 9 | T+45, 09:32 | Do not promise any recovery time until NAS status and a test restore are known. Correct nothing yet to Alpen Retail, because no recovery time had been promised | Managing Director | IT Lead with MSP | Test restore result due before T+75 | Group noted the gap: work after Friday 22:04 is not in the last backup |
| 10 | T+52 | Operations to run today's remaining dispatch on paper and phone lists, using Friday's plan plus driver calls | Operations Lead | Operations Lead | Immediate | Accepted as workaround for today only |
| 11 | T+60, 09:47 | Log insurer notification today, well inside the 24-hour policy deadline (by Tuesday 08:47). Use insurer-appointed forensics, do not hire a separate firm | Managing Director | Finance Lead | Today, in scenario | Group had not raised the insurer until the facilitator's Inject 5, although the policy detail was in the scenario brief |
| 12 | T+66 | GDPR: treat as a likely notifiable personal data breach on current facts (HR share encrypted, exfiltration claimed and not ruled out). Prepare notification for the supervisory authority within 72 hours of awareness (by Thursday 08:47), to be confirmed with legal advice | Managing Director, with HR / Office Lead | HR / Office Lead, with legal adviser | Draft by T+90, filing decision after legal advice | Reasoning recorded. Decision noted as dependent on forensic findings on exfiltration |
| 13 | T+70 | NIS2: applicability to a 50-person logistics firm is unclear to the group. Log as an open question, seek legal advice today, do not assert either way. Note the staged reporting pattern (24-hour early warning, 72-hour notification, one-month final report) in case it applies | Managing Director | Finance Lead to instruct legal adviser | Legal question sent today, in scenario | This was the weakest area in the run; see the after-action report |
| 14 | T+75, 10:02 | Restore order once forensics clear it: Operations share first, Finance share second, HR share last and only under the breach assessment. Full restore expected to take 6 to 10 hours after it starts | Managing Director | IT Lead with MSP | Restore plan ready for forensic clearance | Finance Lead dissented on being second, accepted the reasoning about Tuesday deliveries |
| 15 | T+82 | Before users reconnect: forensic clearance, reset passwords on both Entra ID and local Active Directory, and keep VPN disabled until MFA is enabled on it | Managing Director | IT Lead | Conditions logged, no time promised | Added after facilitator prompt about the unknown entry route |
| 16 | T+88 | Next updates: staff and Alpen Retail at 12:00 scenario time, insurer as forensics are appointed, leadership review at 16:00 | Managing Director | Customer / Communications Lead | 12:00 and 16:00 scenario time | Closing decision of the run |

Open questions carried to the debrief (example run):

| # | Question | Who could answer it in a real incident | Logged at |
|---|---|---|---|
| 1 | How did the attackers get in, and is access still open? | Insurer-appointed forensic firm | T+15 |
| 2 | Was data actually copied, and if so, what? | Forensic firm, from logs and leak-site evidence | T+30 |
| 3 | Does NIS2 reporting apply to Nordspree, and to which authority? | Legal adviser | T+70 |
| 4 | Is the NAS fully clean, beyond the one successful test restore? | MSP with forensic firm | T+75 |
