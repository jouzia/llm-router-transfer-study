# Research 3 — Version 1

This directory contains the published documentation for the completed Research 3 cost–accuracy routing experiment.

## Documents

- [Version 1 Research Report](./RESEARCH3_VERSION_1_REPORT.md)
- [Version 2 Research Roadmap](./RESEARCH3_VERSION_2_ROADMAP.md)
- [Tokenizer Audit (JSON)](./audits/tokenizer_audit.json)
- [Tokenizer Audit Summary (CSV)](./audits/tokenizer_audit_summary.csv)

## Version 1 at a glance

- Fit observations: 420
- Validation observations: 104
- Datasets: ArenaHard Coding, Creative Writing, Math
- Clusters: 32
- Random seed: 42
- Embedding model: `BAAI/bge-small-en-v1.5`
- Tokenizer limit: 512 tokens
- Queries exceeding 512 tokens: 87/524 (16.60%)

At λ = 0.1, the positive-cost sensitivity condition reduced observed validation cost by approximately 29.83%, while macro accuracy changed by −0.94 percentage points. The paired accuracy interval crossed zero; the paired cost-saving interval remained above zero.

## Scope and limitations

This is an offline, validation-only experiment. There is no frozen test set, and external generalization or production performance is not established. The tokenizer audit found that some queries were right-truncated at 512 tokens. See the full report for methodology, results, uncertainty analysis, and claim boundaries.

The full Kaggle release package and its curated manifest were verified in the experiment workspace. This GitHub directory publishes the research documentation and tokenizer-audit summaries; it does not claim to contain all experiment outputs or raw datasets.
