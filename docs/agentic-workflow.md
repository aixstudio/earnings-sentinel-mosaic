# Agentic workflow — Who can change the finding?

**Joseph Shi · Mosaic AI integration and evaluation · verified December 20, 2026.**

**The research desk needed an explanation of a reversal.** At 4:40 p.m. Eastern on 29 October 2026 it had a reason to worry. At 4:52 p.m. it had evidence of continuity. Which part of that work benefits from a language model?

In the earlier Cortex study, an agent coordinated structured research and document search. In this Databricks replay, the question, evidence and cutoffs were known in advance. A single Python job handled that sequence. Mosaic AI drafted explanations afterward. No autonomous agent selected tools or changed the finding in this run.

## The briefing a portfolio manager needs

> The customer group accounted for 18% of Q3 2026 revenue. Its subsidiary renewed at the same volume with no gap. That removes the reason to assume a customer exit. Reported Q3 revenue stands. Investigate why the filing reached us 15 days after publication.

This is an edited example. The distinction between the group and its subsidiary matters. Assigning the entire 18% to the signatory would tell the manager the wrong business was exposed.

## What happened when the brief changed?

On 20 December 2026 I compared drafts from three models on Mosaic AI. The revised brief made the dates and business roles explicit. I reviewed the text against the verified findings.

| Draft pair | Original request | Clarified request |
| --- | --- | --- |
| A | Blurred public availability and desk receipt. Added an unsupported claim about past practice. | Identified the group correctly. Reported 13 minutes instead of 12. |
| B | Distinguished the dates. Assigned the group’s share to the subsidiary. | Corrected attribution and elapsed time. Omitted the unchanged quarter. |
| C | Distinguished the dates. Left group attribution implicit. | Identified the group, signatory and 12 minutes correctly. Left the delay unexplained and omitted the unchanged quarter. |

The first two comparisons used the same output allowance. The third required more room to finish. Each completed condition has one sample. These examples reveal failure modes and provide too little evidence to rank models.

## Where an agent could help next

An analyst could ask, “Which other holdings depend on this supplier?” A proposed research agent could look up those relationships, retrieve only materials available at the chosen cutoff and cite each source. The current replay lacks that retrieval path.

Before introducing it, I would test a request that tempts the agent to use the late filing at 4:40 p.m. A convincing answer citing that document would fail the test. The same cutoff must govern structured facts and retrieved passages.

The portfolio manager retains position authority. The demonstrated model calls had no trading, publishing or assessment-writing tools.

[Architecture](architecture.md) · [Review criteria](design-contracts.md) · [All guides](../README.md#explore-the-design)
