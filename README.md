# Earnings Sentinel on Databricks Mosaic AI

**The stock fell after hours. Which assumption in the earnings forecast changed?**

In this synthetic equity research case, a wire reports that a major customer is ending a supply agreement. The issuer’s shares fall. The customer group accounted for 18% of the quarter’s revenue. How much of that business is actually at risk?

The research desk has two problems. It needs to establish whether the customer relationship continues and explain why its assessment changed twelve minutes after the headline.

**The conclusion** — The subsidiary renewed at the same committed volume, effective 1 January 2027. The desk could set aside the customer-exit concern. The replay cannot tell us how much of the stock move the headline caused or how likely a future cut is.

**Joseph Shi — Principal Architect, Agentic AI & Data Platform.** Independent synthetic proof of concept. Databricks replay and Mosaic AI evaluation verified December 20, 2026.

[Explore the design](#explore-the-design) · [Review the evidence](docs/technical-design.md) · [Inspect the interfaces](docs/mosaic-interfaces.md)

## What the desk knew on 29 October 2026

| Eastern time | Evidence available to the desk | Research assessment |
| --- | --- | --- |
| 4:40 p.m. | Expiring contract and reported revenue figures. Renewal unconfirmed. | Open review. The 18% measures historical concentration. A loss estimate would be premature. |
| 4:52 p.m. | A filing published on 14 October 2026 reaches the desk. A subsidiary signed the renewal. | The renewal covers the relationship under the scenario rules. Reported quarterly revenue is unchanged. |
| Replay of 4:40 p.m. after the update | The original three records, with the later receipt excluded. | The original review and citations return exactly. |

**The open question for the data team** — Why did a public filing take 15 calendar days to reach the desk? The simulation establishes the delay. Its cause remains unknown.

## From business meaning to replay

The earlier Snowflake Cortex demonstration established why the subsidiary’s agreement mattered to the parent company’s relationship. The Databricks experiment kept those business facts fixed and changed when the desk could use the filing.

### Artifact 1 — What changed in twelve minutes?

```mermaid
---
title: "Artifact 1 — What changed in twelve minutes?"
---
%%{init: {"themeVariables":{"fontSize":"15px"},"flowchart":{"nodeSpacing":16,"rankSpacing":20,"padding":6,"diagramPadding":4,"subGraphTitleMargin":{"top":2,"bottom":2}}}}%%
flowchart TB
    subgraph EARLY["① 29 OCT 2026 · 4:40 PM ET"]
        direction LR
        NEWS["<b>Exit headline</b>"] --> FIRST["Three records"] --> OPEN["<b>Open review</b>"]
    end
    subgraph LATE["② 29 OCT 2026 · 4:52 PM ET"]
        direction LR
        FILING["<b>Renewal arrives</b>"] --> FOUR["Four records"] --> COVER["<b>Group covered</b>"]
    end
    subgraph CHECK["③ REPLAY OF 4:40 PM ET"]
        direction LR
        REWIND["Use original cutoff"] --> MATCH["<b>Same review</b><br/>Same citations"]
    end
    EARLY == "add filing" ==> LATE
    LATE -- "recheck history" --> CHECK
```

**Legend.** The thick arrow marks the new evidence. The last frame shows a verification step after the update.

**Explanation.** The desk learned about an existing agreement twelve minutes after the headline. The contract terms and reported Q3 2026 revenue stayed fixed throughout the replay.

## What I built on Databricks

1. **Reconstruct the evidence.** Check both public availability and desk receipt against each cutoff.
2. **Assess the exposure.** Run deterministic Python in a serverless Databricks job. Preserve each finding and its supporting records.
3. **Verify the history.** Write two linked assessments to a Delta table governed by Unity Catalog. Read them back and compare the full report with the local reference.
4. **Review the explanation.** Give models on Databricks Mosaic AI the verified findings. Check the resulting drafts separately so a wording error cannot change an assessment.

## Verified on 20 December 2026

The live job matched the local report. One customer case ran at two cutoffs. Four controls, including that case, used the complete evidence set. The renewal became the fourth supporting record at 4:52 p.m. Repeating that cutoff produced no third assessment within the run.

## What would change the investment thesis?

| Change tested independently | Outcome |
| --- | --- |
| Reword the same headline | Coverage still holds. |
| Reduce the purchase commitment | Reopen the exposure review. |
| Introduce a gap between agreements | Reopen the exposure review. |

The desk can use these tests to identify what to watch in the next disclosure. Estimating the odds of a reversal would require historical outcomes from comparable cases.

## What the model comparison revealed

One draft blurred the difference between a public filing and its arrival at the desk. Another assigned the customer group’s revenue share to the subsidiary that signed the agreement. Clarifying those roles improved both drafts, although one still misstated the elapsed time.

A third model completed both briefs with a larger output allowance. Its revised answer correctly distinguished the dates, elapsed time and customer group. It omitted the unchanged quarter. This small experiment used different output limits and cannot establish a model ranking.

**Design decision** — Calculate intervals in code, identify the owner of every financial measure and require the briefing to state what changed and what stayed fixed.

## Beyond earnings

A factory shutdown could affect several listed companies differently. A manufacturer with a qualified backup supplier may face a different outlook from one that depends on the closed plant. The same replay pattern could test the evidence behind each forecast revision.

Measuring a stock’s reaction requires a separate study of prices, benchmarks and competing news. This experiment used fictional events and measured no market returns. The portfolio manager retains the trading decision.

## Explore the design

| Read | Question it answers |
| --- | --- |
| [Architecture](docs/architecture.md) | Where do the replay and model calls run? |
| [Agentic workflow](docs/agentic-workflow.md) | Which decisions belong to code, a model and the portfolio manager? |
| [Schema design](docs/data-model.md) | How can two different findings both be defensible? |
| [Design contracts](docs/design-contracts.md) | What prevents a late filing from changing the earlier answer? |
| [Mosaic AI interfaces](docs/mosaic-interfaces.md) | What do SQL, YAML and Python contribute? |
| [Technical review](docs/technical-design.md) | What passed, what failed and what remains untested? |

The [technology inventory](docs/mosaic-interfaces.md#languages-and-tools) maps Python, Spark SQL, Delta Lake, Unity Catalog, Lakeflow Jobs and Mosaic AI Model Serving to the work each performed.

**Joseph Shi** — [aixstudio](https://github.com/aixstudio) — designed the architecture, implemented the Databricks replay and validated the results. AI coding assistants supported development and editorial work.

This independent project shares the design and selected examples. The implementation and run records remain private. All scenario companies, contracts and market events are fictional. No Databricks endorsement or client deployment is implied.
