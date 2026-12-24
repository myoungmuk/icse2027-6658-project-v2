# ICSE 2027 #6658 · R5

**Beyond %Resolved: Reassessing SWE-bench Through Human and LLM Code Review**

Myeongmuk Kang and Geunseok Yang

- [R5 manuscript PDF](manuscript/20261223-v5/icse2027-6658_r5.pdf)
- [Matching LaTeX source](manuscript/20261223-v5/) · [Source ZIP](manuscript/20261223-v5/icse2027-6658_source_r5.zip)
- [Original pilot](historical_analysis/data/human_study/) · [SHA-256 checksums](SHA256SUMS.txt)

## Reproducing R5

R5 uses the original single-author pilot only. One author reviewed 40 patches across 20 issues, with one agent patch and one developer patch per issue.

- **Author pilot.** Follow the [review form](historical_analysis/data/human_study/review_form.md) and join [responses_rater1.csv](historical_analysis/data/human_study/responses_rater1.csv) to [key.json](historical_analysis/data/human_study/key.json) by packet identifier. Keep the issue identifier for paired comparisons.
- **Model reviews.** See the [analysis instructions](historical_analysis/REPRODUCE.md) and [prompt variants](historical_analysis/PROMPTS.md). For the cross-agent comparison, use the paired Qwen-14B column.
- **Snapshot.** The [archived analysis](https://github.com/myoungmuk/icse2027-6658-project-v2/tree/v25c-artifact-r5/historical_analysis) is the version cited in the manuscript.

## Patch provenance

The first file's Git `index` line distinguished the two sources in every archived Agentless pair. On Lite it appeared in 96/96 agent patches and 0/96 developer patches. On Verified the counts were 194/194 and 0/194. Whether reviewers relied on this cue is unknown.

To check the counts, join `packets.jsonl` to `packets_key.json` on `packet_id` in each [review packet](historical_analysis/data/review_packets/) split. Inspect only the first file header before its first hunk. Count lines starting with `index ` once per patch and group by `candidate_source`.

The original 40 judgments are the only human evaluation in R5. Separate follow-up experiments and other archived analyses are outside the paper's scope.

## Verification

Run these commands from the repository root.

```sh
python3 tools/verify_manifest.py
sha256sum --check SHA256SUMS.txt
```

[Third-party rights notices](historical_analysis/THIRD_PARTY_NOTICES.md) apply to the upstream materials.

