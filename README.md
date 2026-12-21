# Earnings Sentinel on Databricks Mosaic AI

**The stock fell after hours. Which assumption in the earnings forecast changed?**

In this synthetic equity research case, a wire reports that a major customer is ending a supply agreement. The issuer’s shares fall. The customer group accounted for 18% of the quarter’s revenue. How much of that business is actually at risk?

The research desk has two problems. It needs to establish whether the customer relationship continues and explain why its assessment changed twelve minutes after the headline.

## What the desk knew on 29 October 2026

| Eastern time | Evidence available to the desk | Research assessment |
| --- | --- | --- |
| 4:40 p.m. | Expiring contract and reported revenue figures. Renewal unconfirmed. | Open review. The 18% measures historical concentration. A loss estimate would be premature. |
| 4:52 p.m. | A filing published on 14 October 2026 reaches the desk. A subsidiary signed the renewal. | The renewal covers the relationship under the scenario rules. Reported quarterly revenue is unchanged. |
| Replay of 4:40 p.m. after the update | The original three records, with the later receipt excluded. | The original review and citations return exactly. |

**The open question for the data team** — Why did a public filing take 15 calendar days to reach the desk? The simulation establishes the delay. Its cause remains unknown.

## From business meaning to replay

The earlier Snowflake Cortex demonstration established why the subsidiary’s agreement mattered to the parent company’s relationship. The Databricks experiment kept those business facts fixed and changed when the desk could use the filing.

1. **Reconstruct the evidence.** Check both public availability and desk receipt against each cutoff.
2. **Assess the exposure.** Run deterministic Python in a serverless Databricks job. Preserve each finding and its supporting records.
3. **Verify the history.** Write two linked assessments to a Delta table governed by Unity Catalog. Read them back and compare the full report with the local reference.
4. **Review the explanation.** Give models on Databricks Mosaic AI the verified findings. Check the resulting drafts separately so a wording error cannot change an assessment.

The live job matched the local report, including four control scenarios. The renewal became the fourth supporting record at 4:52 p.m. Repeating that cutoff produced no third assessment within the run.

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
