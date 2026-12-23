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
- **Snapshot.** The [archived analysis](https://github.com/myoungmuk/icse2027-6658-project-v2/tree/547f6689e392206c8309c44e37219abe7f9b6dde/historical_analysis) is the version cited in the manuscript.

## Earlier materials

The R3 manuscript is retained for historical reference. The two-round author review was removed from the current branch and remains in Git history. R5 excludes the second round, other human reviews, the factorial experiment and follow-up experiments. The repository inventory covers both current and historical files.

## Verification

Run these commands from the repository root.

```sh
python3 tools/verify_manifest.py
sha256sum --check SHA256SUMS.txt
```

[Third-party rights notices](historical_analysis/THIRD_PARTY_NOTICES.md) apply to the upstream materials.

