# Scenario Brief: Ransomware at Nordspree Logistics GmbH

> **Designed exercise.** Nordspree Logistics GmbH is a fictional company. All names, figures, and events in this brief are invented for training purposes. This brief does not describe a real incident.

Give this brief to every player before the exercise starts. Give nothing else from the pack to players in advance.

## Company profile (fictional)

| Item | Detail |
|---|---|
| Company | Nordspree Logistics GmbH (fictional) |
| Business | Freight forwarding and warehousing for retail and manufacturing customers in Germany and Poland |
| Staff | 50 in total: 38 at the Berlin head office, 12 at the Hamburg depot |
| Annual turnover | EUR 6.2 million |
| Customers | About 120 active customers |
| Largest customer | Alpen Retail Group (fictional), about 18% of revenue, deliveries every weekday |
| Trading pattern | Deliveries are planned the previous evening. Monday is the busiest dispatch day |
| Leadership | Managing Director, Operations Lead, Finance Lead, HR / Office Lead, IT Lead |

The company has no dedicated security staff. Day-to-day IT is one internal IT Lead plus a managed service provider (MSP) on an 08:00 to 17:00, Monday to Friday contract, with a 4-hour response target for high-priority tickets.

## IT setup (fictional, with realistic gaps)

| Area | Setup |
|---|---|
| Productivity | Microsoft 365 Business Premium, 50 licences. Exchange Online, Teams, and OneDrive are in daily use. SharePoint exists but is used lightly, mostly for policies |
| File storage | One on-premises file server, FS01 (Windows Server 2022), holding about 1.8 TB and about 42,000 files across three shares: Operations, Finance, and HR |
| Remote access | VPN for home working. MFA is enforced for Microsoft 365 but **not** for the VPN. This is a known, unfixed gap |
| Endpoint protection | Microsoft Defender for Business (included with the licence) on laptops and FS01. **No EDR product has been deployed yet.** An EDR purchase was approved in principle but not implemented |
| Monitoring | No SIEM, no SOC, no 24/7 monitoring. Alerts go to the IT Lead's mailbox during working hours |
| Backups | Nightly backup of FS01 to a local NAS at 22:00, retained for 14 days. Last successful backup: **Friday 22:04**, before the simulated Monday. There is **no immutable or offline copy**, and the NAS is reachable from the same network as FS01 |
| Restore testing | A full restore has **not been tested in 11 months**. Nobody in the room has done one |
| Identity | Microsoft Entra ID for Microsoft 365. A separate local Active Directory for FS01 and the NAS. Password reuse between the two has never been checked |
| Cyber insurance | Policy in place, renewed two months ago. It requires notification to the insurer **within 24 hours** of a suspected incident and use of the insurer's incident hotline before engaging external forensic firms |
| Personal data | HR share holds staff contracts, payroll data, and copies of ID documents. Finance share holds customer contact details and bank details for suppliers |

These gaps are deliberate. The exercise is about what the group decides despite them, not about guessing a perfect setup.

## The starting situation

It is a Monday morning. At **08:47**, the Operations Coordinator tries to open the day's dispatch plan from the Operations share on FS01 and finds that files will not open and have a new extension, `.locked`. A text file called `README_RESTORE.txt` sits in the share. Dispatch planning for today depends on those files. Everything else, including email and Teams, appears to be working at this point.

That is all the players know at the start. The facilitator reveals the rest through the inject cards.

## Objectives

By the end of the exercise, the group should have practised:

1. **Escalation:** recognising a possible ransomware incident, escalating to the Managing Director and the MSP quickly, and recording when that happened.
2. **Containment decisions:** deciding what to isolate, shut down, or leave running, and weighing the operational cost of each option.
3. **Communication:** agreeing what staff, customers, and (if needed) the press are told, by whom, and when. Saying nothing is also a decision, and it will be logged as one.
4. **Notification and regulatory awareness:** identifying the insurer notification duty (24 hours under the policy), the GDPR 72-hour notification duty to the supervisory authority where personal data is at risk, and NIS2 reporting awareness (early warning within 24 hours, incident notification within 72 hours, for in-scope entities), and deciding what applies to Nordspree and what needs legal advice.
5. **Recovery planning:** establishing whether backups are usable before promising recovery times, and setting recovery priorities when not everything can come back at once.
6. **Decision recording:** keeping a timed decision log that someone outside the room could follow afterwards.

## Ground rules

1. This is a **designed exercise**. Nothing here is a real incident, and no real systems are used or touched.
2. Decide with the information available at that point in the scenario. The facilitator will not confirm facts the company would not yet know.
3. Stay in role. Argue the position your role would argue, including cost and customer pressure.
4. There are no trick answers. There are trade-offs, and the log should show the group saw them.
5. "We would call someone" is not a decision until the group names who, with what information, and by when.
6. Disagreement is useful. The scribe records the decision taken and any dissent, not a false consensus.
7. No blame. The scenario's gaps (no EDR, untested backups, VPN without MFA) are conditions to work with, not anyone's fault in the room.
8. The facilitator can pause the clock for a clarification of the rules, but not to give the group more thinking time on an inject.

## What success looks like

Not "the company recovers by lunch". Success is: escalation happened fast, containment was decided rather than drifted into, nobody promised customers or regulators something the facts did not support, notification deadlines were identified with owners, recovery promises waited for backup facts, and the decision log is complete enough to score.
