# Technical review — What the replay proved

**Joseph Shi · architecture, implementation and validation · reviewed December 20, 2026.**

**A late receipt changed the desk’s assessment while the earlier review remained reproducible.** This is a result from a synthetic engineering exercise. The simulated price move supplies context only.

## Two milestones

| Verification date | Work | Contribution |
| --- | --- | --- |
| 29 November 2026 | Snowflake Cortex baseline | Established how identity, ownership and contract terms determine which renewal matters. |
| 20 December 2026 | Databricks replay and Mosaic AI review | Added the desk’s receipt history, tested two cutoffs, verified stored results and examined the explanations. |

I held the business relationships and rules fixed across the two views. That isolates the effect of receiving the filing. The 12 minutes between the headline and receipt are simulated event time. The 15 calendar days between publication and receipt measure a separate delay whose cause is unknown.

## Replay evidence

| Test | Observed result | What it establishes |
| --- | --- | --- |
| First view, 29 October 2026 at 4:40 p.m. ET | Open review, three citations | Exposure warrants investigation. Loss remains unconfirmed. |
| Updated view at 4:52 p.m. ET | Covered relationship, four citations | A same-group renewal maintains committed volume without a gap. |
| Repeat the update | Two versions total | Duplicate suppression within this run |
| Reconstruct the first view | Original finding and citations matched | The late filing stayed out of the earlier answer. |
| Read the Delta table | Both linked records matched | The stored contents survived the write. |
| Compare the full job report | Matched the local Python result | The same logic behaved consistently in both environments. |

The local and Databricks runs shared the assessment implementation. They could reproduce the same policy error. The comparison tests execution consistency, while the following cases test the meaning of the results.

## Four controls with complete evidence

| Headline | Deciding evidence | Outcome |
| --- | --- | --- |
| Major customer exits | Subsidiary signed a same-group renewal | Covered relationship |
| Second customer will not renew | Separate 12% exposure with no replacement on file | Portfolio manager review |
| Similar name cuts suppliers | Different company with no registered contract | Set aside |
| Unnamed customer reviews vendors | Identity unknown | Keep unresolved |

Only the first case also ran through the two timed views. The other three controls show why resolving one alert cannot clear the whole desk’s queue.

## What could reverse the conclusion?

Three isolated changes tested the revised assessment. Rephrasing the headline left coverage intact. A smaller purchase commitment reopened the review. Moving the renewal to 2 January 2027 also reopened it because 1 January would be uncovered. These scenarios were deliberately chosen. Counting two reversals in three tests gives no estimate of their likelihood.

## Model evaluation and cost

The [draft comparison](agentic-workflow.md) exposed errors in elapsed time, attribution and completeness. A third model exhausted its output allowance on three attempts before completing both requests with a larger allowance. That difference limits comparisons. I would calculate the interval in code and supply the group, signatory and quarter as separate facts in a future briefing workflow.

The serverless job finished and the temporary notebook was removed. The exercise used existing model services and created no persistent serving endpoint. Total billed usage across compute and inference was unverified. The experiment provides no production cost or latency estimate.

## What I would test before a live pilot

- Replay corrections to ownership and policy alongside document receipts.
- Test repeated delivery across independent jobs and concurrent updates.
- Apply the same evidence cutoff to every retrieved passage.
- Evaluate briefing errors over repeated trials with comparable output limits.
- Study market impact separately using observed prices, a benchmark and a record of competing news.

The same approach could test how a plant closure affects several issuers. The first question for each issuer would be whether the desk already knew of a qualified alternate supplier when the news broke.

[Interface examples](mosaic-interfaces.md) · [Architecture](architecture.md) · [All guides](../README.md#explore-the-design)
