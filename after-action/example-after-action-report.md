# Example After-Action Report: Ransomware Tabletop, Nordspree Logistics GmbH

> **Example run, clearly labelled.** This report documents an **example run of a designed exercise with peers**, held on 10 December 2026. Participants are identified by role only. Nordspree Logistics GmbH is a fictional company, and the incident described is a fictional scenario. This is **not client work**, it was **not delivered to a client**, and it is **not a report of a real incident**.

## 1. Exercise summary

| Item | Detail |
|---|---|
| Exercise | Ransomware tabletop, this pack, unmodified |
| Date of example run | 10 December 2026 |
| Duration | 90 minutes, plus a 40-minute debrief the same day |
| Participants | 7 players plus facilitator and scribe. Roles: Managing Director, IT Lead, Operations Lead, Finance Lead, HR / Office Lead, Customer / Communications Lead, MSP Contact (played as a separate role in this run) |
| Scenario | Monday 08:47: operations staff find the Operations share on file server FS01 encrypted at fictional Nordspree Logistics GmbH (50 staff, 38 Berlin and 12 Hamburg, turnover EUR 6.2 million). Ransom demand EUR 185,000 in Bitcoin, 72-hour deadline. About 31,500 of about 42,000 files on FS01 encrypted. Last successful backup Friday 22:04 |
| Materials used | Scenario brief, inject cards 1 to 7, decision log, scoring rubric, all from this pack |

## 2. Decisions taken

The full timed log is in `../facilitator/decision-log.md`, Part B. The decisions that mattered most:

1. **Incident declared and FS01 isolated early** (T+0 to T+6). The group treated the encrypted share as a suspected ransomware incident immediately and isolated FS01, accepting the loss of dispatch planning.
2. **No ransom decision, no attacker contact** (T+15). The EUR 185,000 demand was recorded, payment was not agreed, and contact with the attackers was ruled out pending insurer and legal input.
3. **Evidence preserved** (T+22). No rebuild of FS01, logs kept, ransom note recorded.
4. **Customer and press handled with holding statements** (T+30 to T+36). Alpen Retail Group (about 18% of revenue) received a factual update with a next update time of 10:30 and no recovery promise. The journalist received a short holding reply from a single agreed spokesperson. The leak claim was logged as unverified.
5. **No recovery time promised before backup facts** (T+45). Once the group learned the last successful backup was Friday 22:04, the NAS status was unknown, and a restore had not been tested in 11 months, it held back from promising times and tasked a test restore.
6. **Notifications planned, late** (T+60 to T+70). Insurer notification (24-hour policy deadline, by Tuesday 08:47) was logged with the Finance Lead as owner. A GDPR notification was prepared on the basis that notification within 72 hours (by Thursday 08:47) was likely required, subject to legal advice and forensic findings. NIS2 applicability was left as an open legal question.
7. **Restore order chosen with reasons** (T+75). Operations share first, Finance share second, HR share last and under the breach assessment, against an MSP restore estimate of 6 to 10 hours.
8. **Reconnect conditions set** (T+82). Forensic clearance, password resets across Entra ID and local Active Directory, and VPN kept disabled until MFA is enabled on it.

## 3. Scores (scoring rubric, 1 to 4 per criterion)

| Criterion | Score | Basis |
|---|---|---|
| 1. Detection and escalation | 3 | Incident declared at T+0, MD and MSP engaged with times logged. Escalation ran in sequence rather than in parallel, which cost several minutes. |
| 2. Containment decisions | 3 | FS01 isolated at T+6 with the operational cost stated, evidence preserved. Reconnect conditions were only set after a facilitator prompt at T+82. |
| 3. Communication | 3 | Timed holding statements for staff, Alpen Retail, and the press, with one spokesperson and no unsupported recovery promise. The second staff update was planned late. |
| 4. Regulatory and notification awareness | 2 | Insurer and GDPR deadlines were correctly identified with owners, but only when Inject 5 surfaced them, even though the insurer detail was in the scenario brief. NIS2 was correctly left open for legal advice, but nobody in the group knew the staged reporting pattern before the facilitator stated it. |
| 5. Recovery planning | 3 | Backup facts were checked before times were promised, the data gap after Friday 22:04 was identified, phone and paper workarounds were agreed, and a restore order was chosen with reasons. No fallback was planned in case the full backup proved unusable beyond the small test restore. |
| **Total** | **14 / 20** | Workable, with clear gaps, per the rubric's reading of totals. |

## 4. What the exercise revealed

1. **Escalation worked, preparation did not.** The group reacted well in the first 15 minutes, but nobody had the insurer's hotline requirement ready. The policy detail was in the brief and was still missed until Inject 5. In a real incident, that delay could have led the group to hire its own forensic firm and breach a policy condition.
2. **Backups existed on paper only.** The exercise turned on facts nobody knew at the start: last successful backup Friday 22:04, no immutable or offline copy, NAS on the same network, and no restore test in 11 months. The group handled this honestly once told, but had no way to know it faster.
3. **The VPN gap was known and had stayed open.** MFA on Microsoft 365 but not on the VPN was described in the brief as a known, unfixed gap. It took a facilitator prompt for the group to connect that gap to recovery conditions.
4. **Regulatory knowledge was uneven.** GDPR 72-hour timing was known by the HR / Office Lead. NIS2 was not understood by anyone in the room, including whether a 50-person logistics firm is in scope. The correct outcome (ask a lawyer, log the question) was reached, but by default rather than knowledge.
5. **Customer pressure did not break the group's honesty.** The strongest moment in the run was refusing to promise Alpen Retail Group normal Tuesday service before backup facts were known. The weakest was how long drafting a two-sentence holding statement took (about 8 minutes), because no template existed.
6. **No EDR and no monitoring meant no early warning story.** Within the scenario, the first sign of the incident was a user who could not open a file at 08:47. The group noted that detection depended entirely on staff reporting, and that out-of-hours encryption would have run longer.

## 5. Improvement actions

Owners are roles, because this was an example run with peers and the actions are recommendations for a company in Nordspree's position, not commitments by a real organisation.

| # | Action | Owner (role) | Due date |
|---|---|---|---|
| 1 | Put the insurer hotline number, policy notification deadline (24 hours), and a one-page incident contact list where leadership can reach them out of hours | Finance Lead | 15 January 2027 |
| 2 | Enable MFA on the VPN, or disable VPN access until it is enabled | IT Lead, with MSP Contact | 29 January 2027 |
| 3 | Add an immutable or offline copy to the FS01 backup, separate from the production network | IT Lead, with MSP Contact | 26 February 2027 |
| 4 | Test a full restore of FS01 and record the actual time taken against the 6 to 10 hour estimate | IT Lead | 26 February 2027, then quarterly |
| 5 | Complete the already-approved EDR deployment on laptops and FS01 | IT Lead | 12 March 2027 |
| 6 | Prepare holding statement templates for customers, staff, and press, with a named spokesperson and deputy | Customer / Communications Lead | 29 January 2027 |
| 7 | Get written legal advice on NIS2 applicability and on GDPR notification practice for a firm of this size and sector, and file it with the incident contact list | Managing Director | 26 February 2027 |
| 8 | Re-run this exercise in six months with the restore order and notification steps as the focus | Facilitator / Managing Director | June 2027 |

## 6. Facilitator closing note

The run finished on time, the decision log was complete, and the scores above were agreed in the debrief without dispute. The pack needed no changes to run, except that the facilitator found the gap between Inject 3 and Inject 4 slightly long for this group and may shorten it by 2 to 3 minutes in a future run.
