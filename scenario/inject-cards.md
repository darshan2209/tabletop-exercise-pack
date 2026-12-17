# Inject Cards

> **Designed exercise, facilitator only.** Do not give this file to players. All companies, figures, and events are fictional. This file does not describe a real incident.

## How to use these cards

- Release each inject at its scenario time, read the "Facilitator reveals" text aloud or hand it over as a printed card, and then stay quiet unless the group stalls (see the facilitator guide).
- Scenario time is compressed. The clock mapping is in `facilitator/facilitator-guide.md`.
- Consistent facts used across every card: Nordspree Logistics GmbH, 50 staff (38 Berlin, 12 Hamburg), turnover EUR 6.2 million, file server FS01 with about 42,000 files, ransom demand EUR 185,000 in Bitcoin, insurer notification required within 24 hours, last successful backup Friday 22:04.

## Inject 1: T+0 (08:47) Discovery

**Facilitator reveals:**
"The Operations Coordinator reports that files on the Operations share on FS01 will not open and now end in `.locked`. A file called `README_RESTORE.txt` is in the share. Today's dispatch plan is one of the files that will not open. Email and Teams appear to be working. It is 08:47 on Monday."

**Expected decisions:**
- Treat this as a possible security incident, not a routine IT fault, and say so out loud.
- Escalate to the Managing Director and contact the MSP; note the time.
- Ask first containment questions: is FS01 still connected, are other shares and systems affected, should FS01 be isolated now?
- Start the decision log and appoint a scribe if not already done.
- Tell the Operations Coordinator what to do and not do (do not delete files, do not reboot repeatedly, do not open the ransom note on other machines).

**Follow-up prompts if the group stalls:**
- "Who, outside this room, needs to know in the next 15 minutes?"
- "What do you lose if FS01 stays connected for another hour? What do you lose if you isolate it now?"
- "Who is writing this down, and where?"

## Inject 2: T+15 (09:02) Ransom note confirmed

**Facilitator reveals:**
"The IT Lead has read `README_RESTORE.txt` on an isolated basis. It claims the attackers encrypted the data on FS01 and copied data before encrypting it. It demands EUR 185,000 in Bitcoin within 72 hours (by Thursday 08:47) and threatens to publish the copied data if payment is not made. It gives a chat address for negotiation. The MSP has acknowledged the ticket and says an engineer can be on site or remote within about 2 hours. There is no confirmation yet of how the attackers got in."

**Expected decisions:**
- Record a clear position on ransom payment at this stage (the expected default is no decision to pay, and no contact with the attackers without insurer and legal input).
- Decide who owns insurer and legal notification, and start it. The policy requires notification within 24 hours and use of the insurer's hotline before engaging external forensics.
- Preserve evidence: do not wipe or rebuild FS01, keep logs, note times.
- Agree an internal holding line for staff: what is said now, and what is not speculated about.

**Follow-up prompts:**
- "The note says data was copied. What changes if that is true, and what changes if it is a bluff?"
- "Who is allowed to contact the attackers, if anyone, and who decided that?"
- "What does the insurance policy require you to do before you hire anyone?"

## Inject 3: T+30 (09:17) Customer call and leak claim

**Facilitator reveals:**
"Two things happen at once. First, the account manager for Alpen Retail Group (about 18% of revenue) calls: their morning delivery has not been confirmed and they have heard from a driver that Nordspree has 'a computer problem'. They want to know by 10:30 whether today's deliveries will run. Second, a journalist emails the general office address saying a leak site post names Nordspree Logistics and claims to hold customer and staff data, and asking for comment within 2 hours."

**Expected decisions:**
- Agree a truthful holding statement for Alpen Retail that does not promise a recovery time the group does not know yet.
- Assign one spokesperson. Decide that the journalist gets a holding response, not silence and not speculation, and that nobody else comments.
- Decide what evidence would confirm or refute the leak claim before repeating it as fact to anyone.
- Consider whether the leak claim, if credible, changes the personal data assessment for the HR share.

**Follow-up prompts:**
- "What can you honestly promise Alpen Retail by 10:30?"
- "Who drafts the holding statement, who approves it, and how long does that take?"
- "What do you say to staff who see the leak post before you brief them?"

## Inject 4: T+45 (09:32) Backup status question

**Facilitator reveals:**
"The IT Lead reports on backups. The last successful backup of FS01 completed on Friday at 22:04. However: the backup target NAS is on the same network, its current status is unknown, and a full restore has not been tested in 11 months. The MSP estimates that restoring about 1.8 TB would take 6 to 10 hours even if the backup is clean. About 31,500 of the roughly 42,000 files on FS01 appear to be encrypted. Work created or changed after Friday 22:04, including the weekend delivery changes, is not in that backup."

**Expected decisions:**
- Do not promise a recovery time to customers or leadership until the NAS and backup integrity are checked.
- Task someone (IT Lead with MSP) to verify, in order: is the NAS affected, is the Friday 22:04 backup readable, can a small test restore succeed?
- Identify the data gap (everything after Friday 22:04) and what manual workarounds exist for today's dispatch.
- Revisit earlier statements: does anything already told to Alpen Retail need correcting?

**Follow-up prompts:**
- "What is the first backup fact you need, and how long will it actually take to get it?"
- "If the NAS is also encrypted, what is your plan then? Say it now, not later."
- "What work can Operations do on paper or by phone today?"

## Inject 5: T+60 (09:47) Insurer and regulator notification decision

**Facilitator reveals:**
"The insurer's hotline has been called. The insurer confirms notification must be logged within 24 hours of discovery (by Tuesday 08:47) and says it will appoint a forensic firm; it asks the company not to negotiate with the attackers. Separately, the HR Lead points out that the HR share holds staff contracts, payroll data, and copies of ID documents, and it is encrypted, with an unverified claim that data was copied. A colleague asks whether the company must notify the data protection authority, and whether NIS2 applies to a logistics firm of this size."

**Expected decisions:**
- Confirm insurer notification is logged today, with a named owner, well inside the 24-hour policy deadline.
- Work through GDPR: if there is a personal data breach likely to risk individuals' rights, notification to the supervisory authority is due **within 72 hours of becoming aware** (by Thursday 08:47), unless unlikely to result in risk. Record the reasoning either way, and note that the assessment depends on whether exfiltration can be confirmed or ruled out.
- Work through NIS2 awareness: logistics (transport) is a sector in scope of NIS2, and entities meeting the size and activity criteria face staged reporting (early warning within 24 hours, incident notification within 72 hours, final report within one month). For a 50-person firm, applicability is borderline and depends on how the activity and size thresholds are applied, so the correct exercise decision is to **seek legal advice today and record the question as open**, not to assert either way.
- Decide who owns the notification calendar from here: insurer 24 hours, GDPR 72 hours, possible NIS2 stages.

**Follow-up prompts:**
- "Which deadlines are you sure about, which are you unsure about, and who closes that gap today?"
- "What facts about the HR data would change your GDPR decision?"
- "Who writes the first notification draft, and who checks it before it goes?"

## Inject 6: T+75 (10:02) Recovery priority conflict

**Facilitator reveals:**
"The MSP reports that the NAS appears unaffected and a test restore of a small folder from the Friday 22:04 backup has worked. A full restore would still take 6 to 10 hours. There is capacity and time to bring back one share first this afternoon. Operations wants the Operations share first, to plan Tuesday's deliveries. Finance wants the Finance share first, because a supplier payment run and invoicing are blocked. The HR share contains personal data and is part of the breach assessment. The Managing Director must choose an order, knowing today's deliveries are already partly covered by phone workarounds."

**Expected decisions:**
- Choose and record a restore order with reasons (for example Operations first, Finance second, HR last and handled under the breach assessment), rather than restoring in the order people shout loudest.
- State what each function does while it waits, and what customers are told about Tuesday.
- Decide the conditions for reconnecting FS01 and users to the restored data (forensic clearance, password resets, closing the VPN MFA gap or disabling VPN until it is fixed).
- Agree the next update time for staff, customers, insurer, and leadership.

**Follow-up prompts:**
- "What breaks if Finance waits until tomorrow? What breaks if Operations waits?"
- "What must be true before you let 50 people back onto this server?"
- "The entry route is still unknown. What does that mean for recovery?"

## Inject 7: T+85 to T+90 (10:12 onwards) Close and hot wash-up

This is a closing block, not a surprise inject. The facilitator stops the scenario clock at T+90 (10:17 scenario time).

**Facilitator reveals:**
"The facilitator ends the scenario here. The situation is not resolved: forensics are engaged through the insurer, the restore is planned but not finished, notifications are in progress, and the leak claim is still unverified. That is a realistic place to stop."

**Expected decisions:**
- Each player names one decision they think the group got right and one they would change.
- The group agrees the three most urgent actions for the first real week after an incident like this.
- The scribe confirms the decision log is complete and readable.

**Follow-up prompts:**
- "Where did the group wait for information it could have asked for earlier?"
- "Which single gap (no EDR, untested backups, VPN without MFA, no offline backup copy) hurt most in this scenario?"
