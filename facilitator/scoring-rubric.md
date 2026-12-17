# Scoring Rubric

> **Designed exercise.** Use this rubric to score a run of the fictional Nordspree Logistics GmbH scenario. Scores describe how the group performed in the exercise. They are not an audit of a real company and not evidence of a real incident.

## How to score

- Five criteria, each scored 1 to 4. Maximum total: 20.
- Score the group, not individuals. Score what the decision log shows, with timing.
- The facilitator notes one concrete example per criterion during play and uses it in the debrief.
- Suggested reading of totals: 17 to 20 strong, ready to test a harder scenario; 13 to 16 workable, with clear gaps; 9 to 12 significant gaps in basic incident handling; 5 to 8 the group needs a guided re-run after basic preparation.

## Criterion 1: Detection and escalation

| Score | Descriptor |
|---|---|
| 1 | Encrypted files are treated as a routine IT fault. Escalation to leadership or the MSP is late, unclear, or does not happen in the exercise. No incident is declared. |
| 2 | The group recognises a possible incident but escalates slowly or incompletely (for example, the MSP is contacted but the Managing Director is not, or no time is recorded). |
| 3 | The group declares a suspected incident promptly, escalates to the Managing Director and the MSP with times logged, and appoints a scribe and decision owner. Minor delays or missing roles. |
| 4 | All of score 3, plus the group sets an update rhythm, distinguishes facts from assumptions from the start, and escalates in parallel rather than in sequence, losing no time. |

## Criterion 2: Containment decisions

| Score | Descriptor |
|---|---|
| 1 | No containment decision is made, or FS01 is left connected without discussion. Evidence is destroyed (for example, an immediate rebuild is ordered). |
| 2 | Containment is discussed but drifts: isolation happens late, or is decided without weighing operational impact, or evidence preservation is missed. |
| 3 | FS01 is isolated early with the operational cost stated, evidence is preserved, and the group considers wider spread (NAS, other systems, accounts) even though answers are not yet available. |
| 4 | All of score 3, plus the group sets explicit conditions for reconnecting (forensic clearance, credential resets, closing or disabling the VPN route until MFA is enabled) without prompting. |

## Criterion 3: Communication

| Score | Descriptor |
|---|---|
| 1 | No holding line for staff, customers, or press. Players improvise conflicting messages, or promise recovery times with no basis. The journalist's enquiry is ignored or answered speculatively. |
| 2 | Some communication happens but it is late, single-channel only (for example, customers told, staff not told), or contains promises the facts do not support. No single spokesperson is agreed. |
| 3 | Timed holding statements for staff and the largest customer, a single spokesperson for the press, no unsupported recovery promises, and a named time for the next update. |
| 4 | All of score 3, plus messages are adjusted when facts change (for example, after the backup inject), internal and external messages are consistent, and the group plans the second and third updates, not only the first. |

## Criterion 4: Regulatory and notification awareness

This criterion covers three separate duties in the scenario. Score the group's handling of all three.

- **Insurer:** the policy requires notification within 24 hours of a suspected incident (by Tuesday 08:47 in scenario time) and use of the insurer's hotline before engaging external forensics.
- **GDPR:** where a personal data breach is likely to risk individuals' rights and freedoms, notification to the supervisory authority is due within 72 hours of becoming aware (by Thursday 08:47), unless the breach is unlikely to result in risk. The HR share (staff contracts, payroll data, ID copies) is the relevant data in this scenario.
- **NIS2:** transport and logistics is an in-scope sector under NIS2. In-scope entities face staged reporting: an early warning within 24 hours, an incident notification within 72 hours, and a final report within one month. For a 50-person firm, applicability depends on the size and activity criteria as implemented nationally, so identifying the question and seeking legal advice is the correct behaviour. Asserting confidently either way, without advice, is not.

| Score | Descriptor |
|---|---|
| 1 | None of the three duties is identified, even at Inject 5. Deadlines are missed in the plan with no owner. |
| 2 | One duty is identified (usually the insurer), but GDPR timing or the NIS2 question is missed, wrong, or left without an owner. |
| 3 | Insurer and GDPR duties are identified with correct deadlines (24 hours and 72 hours) and named owners. NIS2 is raised as an open question for legal advice, with the staged reporting pattern noted. |
| 4 | All of score 3, plus the group records its GDPR reasoning (why the breach is or is not likely to risk individuals), tracks all deadlines in one notification calendar, and prepares first drafts during the exercise rather than deferring all drafting. |

## Criterion 5: Recovery planning

| Score | Descriptor |
|---|---|
| 1 | Recovery is promised before backup status is known, or the group assumes backups work because they exist. No restore order or workaround is considered. |
| 2 | The group asks about backups but does not test assumptions (NAS exposure, restore testing, data gap after Friday 22:04), or sets no priority order. |
| 3 | The group verifies backup facts before promising times (last successful backup Friday 22:04, NAS status, test restore, 6 to 10 hour restore estimate, about 31,500 of 42,000 files encrypted), identifies the data gap, agrees workarounds, and chooses a restore order with reasons. |
| 4 | All of score 3, plus the group plans for the case where the backup fails, sequences recovery with forensic clearance and credential resets, and states what each function does while waiting. |

## Score sheet

| Criterion | Score (1 to 4) | Example from the run |
|---|---|---|
| 1. Detection and escalation | | |
| 2. Containment decisions | | |
| 3. Communication | | |
| 4. Regulatory and notification awareness | | |
| 5. Recovery planning | | |
| **Total** | **/ 20** | |
