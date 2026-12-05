# Single-author review

Myeongmuk Kang recorded judgments for 80 review packets across two rounds. Each round includes 20 distinct SWE-bench Verified tasks, with one Agentless patch and one paired developer-merged patch per task.

| Round | Packets | Tasks | Merge | Request changes | Reject |
| --- | ---: | ---: | ---: | ---: | ---: |
| Earlier pilot | 40 | 20 | 28 | 11 | 1 |
| Follow-up review | 40 | 20 | 28 | 12 | 0 |

[Packet-level judgments](author_review_verdicts.csv) records the round, packet and task identifiers, patch source, verdict, and blocking flag. The source field identifies the patch during reanalysis. The evaluation forms omitted an explicit patch-source label. The export contains structured judgments and task identifiers.

The acceptance rates and agreement statistic in manuscript Section IV-E refer to the earlier pilot. The follow-up rows document the additional judgments described in that section. The earlier pilot is also available in its [original response format](../historical_analysis/data/human_study/responses_rater1.csv), with [its packet key](../historical_analysis/data/human_study/key.json).
