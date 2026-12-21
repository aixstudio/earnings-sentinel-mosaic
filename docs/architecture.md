# Architecture — Reconstructing the desk’s view

**Joseph Shi · designed and implemented · reviewed December 20, 2026.**

**Which facts could the analyst defend at 4:40 p.m. Eastern on 29 October 2026?** A database holding the latest contracts would answer with the renewal. A desk replay has to exclude it for twelve more minutes.

The Snowflake Cortex study established how a subsidiary’s agreement can cover a customer group. Databricks picked up the next question by adding publication and receipt times. The two studies ran separately. The Databricks job needed no live connection to Snowflake.

## One serverless notebook job

### Artifact 2 — Two findings in one job

```mermaid
---
title: "Artifact 2 — Two findings in one job"
---
%%{init: {"themeVariables":{"fontSize":"15px"},"flowchart":{"nodeSpacing":16,"rankSpacing":20,"padding":6,"diagramPadding":4,"subGraphTitleMargin":{"top":2,"bottom":2}}}}%%
flowchart TB
    subgraph INPUT["① SYNTHETIC INPUTS"]
        direction LR
        RECORDS["Facts and contracts"] ~~~ RECEIPTS["Publication and receipt"] ~~~ FIXED["Fixed entity map"]
    end
    subgraph JOB["② LAKEFLOW JOBS · PYTHON"]
        direction LR
        FILTER["<b>Apply cutoff</b>"] --> ASSESS["Assess exposure"] --> HISTORY["Link findings"]
    end
    subgraph STORAGE["③ UNITY CATALOG"]
        direction LR
        DELTA[("<b>Delta table</b><br/>Two rows")] -.-> VERIFY["Read back and compare"]
    end
    INPUT -- "supply evidence" --> JOB
    JOB == "write both" ==> STORAGE
```

**Legend.** Numbered frames follow the job. The heavy arrow marks the single write. The cylinder holds the results. The dotted arrow reads them back.

**Explanation.** Python built both versions in memory, checked a repeated cutoff and reconstructed the first view. The notebook wrote both versions together and checked the stored contents. It returned a report for comparison with a local run of the same logic.

The two rows represent business assessments. Counting Delta table commits would answer a different question. See the [logical model](data-model.md) and Databricks guidance on [serverless Lakeflow Jobs](https://docs.databricks.com/gcp/en/jobs/run-serverless-jobs).

## A separate explanation path

### Artifact 3 — From evidence to a desk brief

```mermaid
---
title: "Artifact 3 — From evidence to a desk brief"
---
%%{init: {"themeVariables":{"fontSize":"15px"},"flowchart":{"nodeSpacing":16,"rankSpacing":20,"padding":6,"diagramPadding":4,"subGraphTitleMargin":{"top":2,"bottom":2}}}}%%
flowchart TB
    subgraph REPORT["① VERIFIED REPORT"]
        direction LR
        EARLYVIEW["First finding"] ~~~ LATEVIEW["Revised finding"] ~~~ TIMES["Event times"]
    end
    subgraph DRAFT["② MOSAIC AI MODEL SERVING"]
        direction LR
        REQUEST["Briefing request"] --> TEXT["Draft explanation"]
    end
    subgraph REVIEW["③ EDITORIAL REVIEW"]
        direction LR
        CLOCK["Check dates"] --> GROUP["Check attribution"] --> QUARTER["Check Q3 impact"]
    end
    REPORT -. "supply facts" .-> DRAFT
    DRAFT -- "send draft" --> REVIEW
```

**Legend.** A dotted arrow carries a read-only summary. Solid arrows show drafting and human review.

**Explanation.** A separate client sent selected findings and times to [Mosaic AI Model Serving](https://docs.databricks.com/gcp/en/machine-learning/model-serving/). Reviewers could flag a misleading sentence without creating another assessment. Drafts stayed outside the Delta table.

## Responsibility boundaries

| Question | Owner | Practical limit |
| --- | --- | --- |
| Which records had arrived? | Python replay | Synthetic receipts, fixed identities and policy |
| Is the agreement covered? | Deterministic assessment | Depends on the supplied relationships and terms |
| Did the findings survive storage? | Spark readback of the managed Delta table | Two records in one run |
| Does the briefing preserve the finding? | Human reviewer | Editorial inspection of individual drafts |
| Should the desk change a position? | Portfolio manager | No execution tool in this workflow |

[Workflow and model errors](agentic-workflow.md) · [Design contracts](design-contracts.md) · [All guides](../README.md#explore-the-design)
