# Design contracts — What survives each handoff

**Joseph Shi · architecture contracts · reviewed December 20, 2026.**

**Could an analyst defend both versions of the same research call?** The answer depends on which sources the desk held at each cutoff and whether the original citations survive a later update.

## Contracts exercised on 20 December 2026

| Handoff | Required behavior | Check in the replay |
| --- | --- | --- |
| Source to desk | Record both public availability and receipt with time zones. | Invalid chronology stops reconstruction. A later receipt stays outside the earlier view. |
| Desk to assessment | Apply the cutoff to the source and the facts and contracts it supports. | The 4:40 p.m. view contains no renewal. Its absence leaves the question open. |
| Assessment to history | Preserve evidence with each version and link a revision to its predecessor. | Three citations become four. Repeating 4:52 p.m. creates no third version in the run. |
| History to storage | Preserve the contents of both assessments. | The notebook reads both records back and compares their contents with the in-memory versions. |
| Job to local review | Return the replay, control outcomes and sensitivity tests together. | The full job report matches the local reference. |

All desk times refer to 29 October 2026, Eastern. The headline arrives at publication by assumption. The other sources have distinct receipt records.

## The most revealing test

After processing the renewal, ask for the 4:40 p.m. view again. A system could repeat the original “open review” label while quietly adding the renewal to its citations. That would give the analyst evidence they did not have. The replay compared the full finding, including its evidence, and recovered the original.

## Editorial checks for the desk brief

| Ask the reviewer | What a defensible answer preserves |
| --- | --- |
| Who owns the 18%? | The customer group. Its subsidiary signed the renewal. |
| What changed in twelve minutes? | The desk received the filing. The signing and publication happened earlier. |
| Which period is affected? | The agreement concerns future purchases. Q3 2026 results stand. |
| What remains unknown? | The reason for the delay, the probability of a reversal and the cause of the stock move. |

The review was manual. A failed draft leaves the recorded assessment intact. An automated check before delivery, durable duplicate protection across job runs and historical versions of the ownership map remain future work.

[Evidence model](data-model.md) · [Observed drafting errors](agentic-workflow.md) · [All guides](../README.md#explore-the-design)
