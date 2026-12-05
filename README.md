# ICSE 2027 #6658 · R3

**Beyond %Resolved: Reassessing SWE-bench Through Human and LLM Code Review**

Myeongmuk Kang and Geunseok Yang

- [R3 manuscript PDF](manuscript/20261204-v3/icse2027-6658_r3.pdf)
- [Matching LaTeX source](manuscript/20261204-v3/) · [Source ZIP](manuscript/20261204-v3/icse2027-6658_source_r3.zip)
- [Single-author review materials](author_review/) · [SHA-256 checksums](SHA256SUMS.txt)

## Research materials and reanalysis

| Materials | Where to find them |
| --- | --- |
| Original review packets, unadjusted and adjusted prompts, model verdicts, historical results and reanalysis instructions | [Historical analysis](historical_analysis/REPRODUCE.md) |
| Inputs, frozen prompts, outputs and analysis for the two-model, four-condition factorial experiment (9,624 planned and valid responses) | [Factorial protocol and offline reanalysis](factorial_v21/README.md) · [Raw evidence ZIP](factorial_v21/evidence/factorial_raw_evidence.zip) |
| Judgments by one author across two rounds of 40 packets each, corresponding to Section IV-E of the manuscript | [Single-author review](author_review/) |
| Follow-up controls, paired and held-out results, binary-judge adaptations, and technical or historical checks | [Follow-up](nonhuman_followup/README.md) · [Held-out calibration](task_disjoint_calibration/README.md) · [Binary pilots](binary_pilots/) · [Rationale audit](rationale_case_audit/README.md) · [Technical checks](technical_checks/) · [History checks](postmerge_history/) |

Run these checks from the repository root.

```sh
python3 tools/verify_manifest.py
sha256sum --check SHA256SUMS.txt
```

For the factorial analysis, unzip the evidence bundle and follow its offline instructions. Recorded responses support reanalysis. Exact replay of the hosted Claude inference is limited by missing execution metadata.

[Third-party rights notices](historical_analysis/THIRD_PARTY_NOTICES.md) apply to the upstream materials.
