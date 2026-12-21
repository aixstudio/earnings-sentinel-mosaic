# Schema design — What the desk could know

**Joseph Shi · schema and temporal modeling · reviewed December 20, 2026.**

**A contract can be signed, public and still missing from the desk.** The model keeps those events separate. All dates below describe the synthetic case. Times are Eastern.

| Event | When | Question answered |
| --- | --- | --- |
| Subsidiary signs | 12 October 2026 | Does a successor agreement exist? |
| Filing becomes public | 14 October 2026, 9:00 a.m. | Could the market have seen it? |
| Headline arrives | 29 October 2026, 4:40 p.m. | What prompted the review? |
| Desk receives filing | 29 October 2026, 4:52 p.m. | When can the desk cite it? |
| Old agreement expires | 31 December 2026 | When does current coverage end? |
| Renewal takes effect | 1 January 2027 | Is there a gap? |

## How do facts inherit availability?

### Artifact 4 — Evidence and receipt

```mermaid
---
title: "Artifact 4 — Evidence and receipt"
---
%%{init: {"themeVariables":{"fontSize":"15px"},"er":{"diagramPadding":4,"entityPadding":6,"minEntityWidth":60,"nodeSpacing":40,"rankSpacing":56}}}%%
erDiagram
    direction TB
    SOURCE ||--|| RECEIPT : reaches
    SOURCE ||--o{ FACT : supports
    SOURCE ||--o{ AGREEMENT : records
    SOURCE {
        source id PK
        published time
    }
    RECEIPT {
        source id PK,FK
        received time
    }
    FACT {
        fact id PK
        source id FK
        share decimal
    }
    AGREEMENT {
        deal id PK
        source id FK
        signed date
    }
```

**Legend.** A bar means one. A circle allows zero and a crow’s foot allows many. PK and FK describe logical identity and references. Both diagrams are conceptual views.

**Explanation.** Excluding a late source must also exclude its contracts and figures. Hiding the filing from a citation list alone would still let its renewal influence the first finding.

| Relationship | Cardinality in the replay |
| --- | --- |
| Source to desk receipt | Exactly one per source for this desk |
| Source to financial fact | Zero or more facts, each tied to one source |
| Source to agreement | Zero or more agreements, each tied to one source |

The 18% belongs to the customer group for Q3 2026. The subsidiary signed the next agreement. The replay holds the entity map fixed, so it cannot reconstruct a later correction to ownership.

## How does a finding retain its evidence?

### Artifact 5 — The assessment history

```mermaid
---
title: "Artifact 5 — The assessment history"
---
%%{init: {"themeVariables":{"fontSize":"15px"},"er":{"diagramPadding":4,"entityPadding":6,"minEntityWidth":60,"nodeSpacing":40,"rankSpacing":56}}}%%
erDiagram
    direction TB
    HEADLINE ||--o{ FINDING : prompts
    FINDING ||--|{ CITATION : includes
    HEADLINE {
        item id PK
        published time
    }
    FINDING {
        version id PK
        item id FK
        prior id FK
        cutoff time
        outcome text
    }
    CITATION {
        version id PK,FK
        record id PK
        kind text
    }
```

**Legend.** Each finding has a cutoff and a set of supporting records. The optional prior reference points to the preceding finding for that headline.

**Explanation.** The second finding points back to the first. It adds the renewal to the same three supporting records. Each version carries its own citations, so a reviewer can inspect the original decision after the new evidence arrives.

| Relationship | Cardinality in the replay |
| --- | --- |
| Headline to finding | Zero or more versions, two in the timed case |
| Finding to prior finding | Zero for the first, one for the next |
| Finding to citation | One or more here, three at first and four after receipt |

The job stored one row per finding in a single managed Delta table. Each row carried the assessment details, references and citations together. A model draft has no place in that history.

[Storage path](architecture.md) · [Handoff rules](design-contracts.md) · [All guides](../README.md#explore-the-design)
