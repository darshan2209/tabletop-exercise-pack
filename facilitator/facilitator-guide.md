# Facilitator Guide

> **Designed exercise.** This guide runs a fictional scenario about a fictional company, Nordspree Logistics GmbH. It does not describe a real incident, and running it is not client work unless a facilitator separately delivers it to a real organisation under their own arrangements.

## Before the session

- Read the scenario brief, all seven inject blocks, the decision log, and the scoring rubric.
- Print the scenario brief for each player. Keep the inject cards and rubric with you.
- Set up a visible timer and a decision log (projected, on a whiteboard, or on paper with the scribe).
- Check the room understands the honesty framing: fictional company, 50 staff, no real systems, no real incident.

## Roles reminder

Facilitator, scribe, Managing Director, IT Lead, Operations Lead, Finance Lead, HR / Office Lead, Customer / Communications Lead. Five to eight players. See `README.md` for role descriptions.

## Timing plan: 90 minutes

The exercise compresses a Monday morning. Scenario discovery is at 08:47 (T+0). Scenario T+90 is 10:17.

| Exercise minute | Scenario time | Block |
|---|---|---|
| 0 to 10 | Before 08:47 | Welcome, ground rules, read the scenario brief together |
| 10 | T+0, 08:47 | Inject 1: Discovery |
| 20 | T+15, 09:02 | Inject 2: Ransom note confirmed (EUR 185,000 in Bitcoin, 72-hour deadline to Thursday 08:47) |
| 32 | T+30, 09:17 | Inject 3: Alpen Retail Group call and journalist / leak claim |
| 45 | T+45, 09:32 | Inject 4: Backup status (last successful backup Friday 22:04, restore untested in 11 months, about 31,500 of 42,000 files encrypted) |
| 58 | T+60, 09:47 | Inject 5: Insurer (24-hour notification) and regulator decision (GDPR 72 hours, NIS2 staged reporting) |
| 72 | T+75, 10:02 | Inject 6: Recovery priority conflict (Operations vs Finance vs HR share) |
| 85 to 90 | T+85 to T+90, 10:12 to 10:17 | Inject 7: Close and hot wash-up |

Leave the gaps between injects for discussion. If a group finishes an inject early, do not release the next one early by more than 2 to 3 minutes. Sitting with an unresolved problem is part of the exercise.

## Full script

### Welcome (minutes 0 to 10)

Say, in your own words:

> "Welcome. This is a designed tabletop exercise. The company, Nordspree Logistics GmbH, is fictional: 50 people, logistics, Berlin and Hamburg, EUR 6.2 million turnover. Nothing we discuss is a real incident, and we will not touch any real system. For the next 90 minutes you are the leadership and IT group of that company on a difficult Monday morning. Decide in role, decide with what you know at the time, and make sure the scribe can write each decision down. There are no trick answers. I will release new information on a timer, and I will not confirm things the company would not know yet. At the end we will do a short hot wash-up, and we will score the run against a rubric I will show you in the debrief, not during play."

Then: read the scenario brief aloud or give 4 minutes of silent reading. Confirm the scribe and the decision log. Start the timer and release Inject 1.

### Running each inject

1. Read the reveal text exactly as written. Tone stays flat and factual.
2. Start discussion with one open question: "What do you do first?"
3. Push for named owners and times: "Who does that, by when, and how do we know it happened?"
4. Make the scribe read back each decision before you move on.
5. Note scores privately against the rubric as you go. Do not announce scores during play.
6. Release the next inject on time even if discussion is unfinished, and say so: "I am moving the clock on. The open item stays open in the log."

### Handling stalled discussion

Stalls are normal. Use these in order:

1. **Silence first.** Wait 20 seconds. Groups often restart on their own.
2. **Name the decision, not the topic.** "The decision in front of you is whether to isolate FS01 now. What are the options?"
3. **Use the card's follow-up prompts.** Each inject card has three, written for this purpose.
4. **Force a provisional decision.** "Choose the option you would defend at 10:30, log it as provisional, and move on."
5. **Split the question.** Separate facts ("is the NAS affected?") from judgements ("do we tell Alpen Retail?"). Park fact questions as tasks with owners.
6. **Bring in a silent role.** Ask the Finance or HR Lead directly what their function needs.
7. **Move the clock.** If a group has circled twice, log the item as undecided, note it for scoring and the debrief, and release the next inject. An undecided item is a finding, not a failure of facilitation.

Common stalls and what they usually mean:

| Stall | Likely cause | Facilitator move |
|---|---|---|
| Waiting for technical certainty | Group wants the MSP to solve it | "The MSP arrives in about 2 hours. What happens before then?" |
| Arguing about paying the ransom at length | It feels like the central decision | "Park payment. Insurer and legal input come first. What else is due today?" |
| Drafting statements word by word | Avoiding the harder decision behind the statement | Set a 3-minute drafting limit, one drafter, MD approves |
| Treating the leak claim as proven, or dismissing it | No evidence step defined | "What would confirm or refute it, and who checks?" |

### What not to do

- Do not invent new facts beyond the inject cards. If asked something the cards do not cover, say: "The company does not know that yet." Log it as an open question.
- Do not rescue the group from a missed deadline. If nobody mentions the insurer until Inject 5, that gap is a scoring point and a debrief point.
- Do not let one player answer for every role.

## Scoring notes

Score with `facilitator/scoring-rubric.md` across five criteria, 1 to 4 each, maximum 20.

- Score decisions and their timing, not eloquence. A clear decision made late scores lower than the same decision made on time.
- Score what the log shows. If it was discussed but not decided or not logged, treat it as partial at best.
- Note one concrete example per criterion during play. Scores without examples are hard to defend in the debrief.
- Score the group, not individuals.
- Typical first-run scores for a group with no prior exercise are 10 to 14 out of 20. A score of 4 on any criterion should be rare and evidence-based.

## Debrief (30 to 45 minutes, after the 90 minutes)

Run this the same day if possible. Work through the decision log in time order.

Debrief questions:

1. Where did escalation work, and where did time pass before the right person knew?
2. Which containment decision was hardest, and what information would have made it easier?
3. What did we tell Alpen Retail Group, the journalist, and staff, and would we stand by each of those statements now?
4. Which notification deadlines did we identify unprompted (insurer 24 hours, GDPR 72 hours, NIS2 staged reporting), and which only surfaced at Inject 5?
5. When did we first ask whether the backups were usable, and what did we promise before we knew?
6. How did we choose the restore order, and who disagreed?
7. Which of the known gaps hurt most: no EDR, VPN without MFA, no immutable or offline backup copy, restore untested in 11 months, no SIEM or monitoring?
8. What are the five improvement actions, who owns each, and by when?
9. What would we do in the first 30 minutes of a real Monday like this, starting tomorrow, that we did not do in the exercise?

Close the debrief by agreeing owners and dates, then write the after-action report from the log, the scores, and these answers within a week, using `after-action/after-action-template.md`.
