# Mosaic AI interfaces — From stored findings to a draft

**Joseph Shi · public companion prepared December 20, 2026.**

**Which interface owns each part of the replay?** These small examples illustrate a job boundary, a read-only view, a time calculation and a model request. The names are illustrative. The private notebook, deployment files and prompts are omitted.

## YAML for the job boundary

```yaml
resources:
  jobs:
    research_replay:
      name: research-replay
      tasks:
        - task_key: compare_views
          notebook_task:
            notebook_path: ./example.ipynb
```

The measured replay ran as one serverless notebook task. This example uses the [Databricks bundle syntax](https://docs.databricks.com/gcp/en/dev-tools/bundles/job-task-types) to illustrate that shape. The notebook path is a placeholder. The model comparison ran separately.

## SQL for inspecting the history

```sql
SELECT observed_at, conclusion, citation_count
FROM example_history
ORDER BY observed_at
```

Assume a view of one headline with one row per assessment. The analyst should see the change in evidence as well as the outcome.

| Observed on 29 October 2026, ET | Conclusion | Citations |
| --- | --- | ---: |
| 4:40 p.m. | Open review | 3 |
| 4:52 p.m. | Group covered | 4 |

The example projects three fields for a reader. The measured notebook used Spark to compare the complete stored assessments with the expected records.

## Python for elapsed time

```python
from datetime import datetime, timezone


def elapsed_seconds(start: datetime, end: datetime) -> int:
    if start.utcoffset() is None or end.utcoffset() is None:
        raise ValueError("time zone required")
    delta = end.astimezone(timezone.utc) - start.astimezone(timezone.utc)
    if delta.days < 0 or delta.microseconds:
        raise ValueError("expected a nonnegative whole number of seconds")
    return delta.days * 86400 + delta.seconds


headline = datetime.fromisoformat("2026-10-29T16:40:00-04:00")
receipt = datetime.fromisoformat("2026-10-29T16:52:00-04:00")
assert elapsed_seconds(headline, receipt) == 720
```

One model wrote “13 minutes.” A proposed improvement is to provide the computed interval of 720 seconds, or 12 minutes, with the verified findings. Comparing instants in UTC also handles different offsets.

## JSON for the drafting request

```json
{
  "messages": [
    {
      "role": "user",
      "content": "<briefing request and selected verified facts>"
    }
  ]
}
```

This fragment shows the [chat request format](https://docs.databricks.com/gcp/en/machine-learning/model-serving/query-chat-models). The client selects the facts. The model receives no database or trading tools. The [draft review](agentic-workflow.md) explains why attribution still needs checking.

## Languages and tools

| Language or specification | Role |
| --- | --- |
| Python | Assessment, replay, comparisons and model client |
| Spark SQL | Catalog and schema creation in the notebook |
| JSON | Synthetic records, serialized assessments and run report |
| YAML | Illustrative job declaration in this guide |
| Mermaid | Architecture and logical model diagrams |

| Platform or tool | Role in the work |
| --- | --- |
| Lakeflow Jobs | Serverless execution of one notebook task |
| PySpark and Delta Lake | Write and read back the paired findings |
| Unity Catalog | Govern the managed table in a separate catalog |
| Mosaic AI Model Serving | Draft explanations from verified results |
| Databricks SDK for Python | Submit model requests and collect responses |
| Git and GitHub | Version and publish the documentation |

**Local checks on 20 December 2026.** The SQL example returned the two expected rows in an in-memory test. The YAML and JSON parsed, and the Python example passed checks for elapsed time, offsets and invalid inputs. These checks made no cloud calls.

[Architecture](architecture.md) · [Technical review](technical-design.md) · [All guides](../README.md#explore-the-design)
