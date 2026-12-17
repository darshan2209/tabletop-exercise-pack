# Tabletop Exercise Pack for a Small Company

A ready-to-run, discussion-based ransomware tabletop exercise for a company of about 50 people. It takes 90 minutes, needs no live systems, and produces a decision log, scores, and an after-action report.

> **Status and honesty note**
>
> This is a **designed exercise**. All companies, people, figures, and events in this pack are fictional. The after-action report in `after-action/example-after-action-report.md` documents an **example run with peers**, using roles instead of real names. It is **not client work**, it was **not delivered to a client**, and it does **not describe a real incident**. Nothing in this pack should be cited as professional incident-response experience or as work performed for Nordspree Logistics GmbH, which does not exist.

## The scenario in one paragraph

Nordspree Logistics GmbH is a fictional logistics firm with 50 staff (38 in Berlin, 12 at a Hamburg depot) and annual turnover of EUR 6.2 million. On a Monday morning at 08:47, an operations coordinator finds the shared drive on file server FS01 encrypted. Over a simulated 90 minutes, participants deal with a ransom note demanding EUR 185,000 in Bitcoin, a leak claim, a major customer calling, uncertain backups, and notification decisions under GDPR and NIS2. There is no technical hands-on element. The value is in the decisions, the order they are made in, and who makes them.

## Who it is for

- Small companies (roughly 20 to 100 staff) with a small or outsourced IT function
- A managing director, operations lead, finance lead, IT lead or managed service provider (MSP) contact, HR or office lead, and a communications or customer-facing lead
- Facilitators who want a complete pack without building injects, scoring, and templates from scratch

It assumes no dedicated security team, no SOC, and no EDR. Those gaps are part of the scenario, not a mistake in it.

## How to run it

### Roles

| Role | Who usually plays it | Responsibility in the exercise |
|---|---|---|
| Facilitator | One person, not a player | Reveals injects on time, keeps the clock, records scores |
| Scribe / decision logger | One person, can double as facilitator in a small group | Fills in the decision log as decisions are made |
| Managing Director (MD) | Senior leader | Owns decisions on payment, shutdown, and external statements |
| IT Lead | Internal IT or MSP contact | Containment, backup status, recovery options |
| Operations Lead | Operations manager | Impact on deliveries and customers, workarounds |
| Finance Lead | Finance manager | Insurer, bank, payment and cash-flow questions |
| HR / Office Lead | HR or office manager | Staff communication, personal data questions |
| Customer / Communications Lead | Account or office lead | Customer calls, holding statements, media handling |

Five to eight players work well. With fewer people, combine Finance with MD and HR with Communications.

### Timing (90 minutes)

| Time | Block |
|---|---|
| 0 to 10 min | Welcome, ground rules, scenario brief |
| 10 to 85 min | Injects 1 to 7, released on the timeline in `scenario/inject-cards.md` (exercise clock T+0 to T+75) |
| 85 to 90 min | Hot wash-up: three things that worked, three things that did not |

The exercise clock is compressed. T+0 in the scenario is the discovery at 08:47 on the simulated Monday, not the start time of the meeting. The facilitator guide maps exercise minutes to scenario time.

A fuller debrief (30 to 45 minutes, same day or within a week) is strongly recommended and is scripted in `facilitator/facilitator-guide.md`. The after-action report should be written from that debrief.

### Materials

- Printed or shared copies of `scenario/scenario-brief.md` (one per player)
- Inject cards, kept by the facilitator only (`scenario/inject-cards.md`)
- Decision log, blank (`facilitator/decision-log.md`)
- Scoring rubric, facilitator only (`facilitator/scoring-rubric.md`)
- After-action template (`after-action/after-action-template.md`)
- A visible timer, a whiteboard or shared note for open questions, pens
- No laptops connected to real systems are needed. Players should not log into real accounts during the exercise.

### Ground rules (summary)

Full ground rules are in the scenario brief. The short version: this is a designed exercise, decisions are made with the information available at that point, there are no trick answers, players stay in role, and nothing discussed is a real incident.

## File map

| File | Purpose |
|---|---|
| `README.md` | This file: overview, roles, timing, materials |
| `scenario/scenario-brief.md` | Fictional company profile, IT setup, objectives, ground rules. Given to all players |
| `scenario/inject-cards.md` | Seven timed injects with facilitator reveals, expected decisions, and follow-up prompts. Facilitator only |
| `facilitator/facilitator-guide.md` | Full facilitator script, 90-minute timing plan, handling stalled discussion, scoring notes, debrief questions |
| `facilitator/decision-log.md` | Blank decision log template, plus the filled example-run version |
| `facilitator/scoring-rubric.md` | Scoring criteria with 1 to 4 descriptors, including GDPR and NIS2 awareness |
| `after-action/example-after-action-report.md` | Write-up of the example run with peers: decisions, scores, findings, improvement actions |
| `after-action/after-action-template.md` | Blank after-action report template for a real run of this exercise |
| `reflection.md` | Short, factual reflection on what designing and running the exercise showed |
| `LICENSE` | MIT licence for reuse of these materials |

## Reuse

The materials are released under the MIT licence (see `LICENSE`). Adapt the company profile, figures, and injects to your own organisation, and keep the fictional labelling on anything you have not replaced.

## Author

Darshangiri Goswami (GitHub: [darshan2209](https://github.com/darshan2209)). Portfolio project. Designed exercise, not a record of client work.
