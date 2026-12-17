# Reflection

> This reflection covers designing this pack and the example run documented in `after-action/example-after-action-report.md`. It is a reflection on a **designed exercise**. It is not a claim of professional delivery to a client, and the scenario it discusses is fictional.

## What designing the exercise showed

Writing the scenario required making specific choices that general guidance leaves open. A backup is not a recovery plan until someone states when it last succeeded (Friday 22:04 in this scenario), where it sits (a NAS on the same network), and whether a restore has been tested (not in 11 months). Putting numbers on those points changed the injects from discussion topics into decisions with deadlines.

The timeline also forced a choice about order. In the pack, the customer and press pressure (Inject 3) arrives before the backup facts (Inject 4). That order was deliberate. It tests whether a group will promise a recovery time before it has the facts to support one. In the example run, the group did not, which was the clearest positive result of the run.

Regulatory content was the hardest part to write accurately. The GDPR 72-hour rule is widely quoted and often simplified. NIS2 was harder: whether a 50-person logistics firm is in scope is not a question the pack could honestly answer with a yes or no. The pack therefore scores the group on identifying the question and seeking advice, rather than on reciting an answer. That felt like the correct design decision, and the example run supported it, because no participant could state the NIS2 position confidently.

## What the example run showed

Three observations from the example run on 10 December 2026 (scores and detail are in the after-action report):

1. Reaction was stronger than preparation. Escalation and containment scored 3 out of 4. Notification awareness scored 2 out of 4, and the gap was not willingness. The insurer requirement was in the written brief and was still missed until it was injected.
2. Drafting was slower than deciding. The group agreed what to tell the largest customer quickly and then spent about 8 minutes wording a two-sentence holding statement. Templates would have removed most of that time.
3. Known gaps stayed abstract until recovery depended on them. VPN access without MFA was described in the brief as a known gap. It only became a decision when the group was asked what had to be true before reconnecting users.

## Limits of this pack

A tabletop tests decisions and discussion. It does not test whether a restore actually works, whether staff would recognise an encrypted file at 08:47 on a real Monday, or how the group would perform after several days rather than 90 minutes. Scores from a tabletop should not be presented as evidence of real incident readiness. A technical restore test and an out-of-hours contact test would cover different ground and are listed as actions in the example report for that reason.

## What I would change in a second version

- Shorten the gap between Inject 3 and Inject 4 for groups that decide quickly.
- Add an optional eighth inject for groups that finish early: a second leak post with a sample of real-looking data, to test how the group re-assesses the GDPR position.
- Add a one-page notification calendar as a separate handout, since two groups' worth of deadlines (insurer, GDPR, possible NIS2 stages) were hard to hold in the decision log alone.
