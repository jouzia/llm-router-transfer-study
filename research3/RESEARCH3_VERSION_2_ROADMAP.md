# Research 3 — Version 2 Roadmap

**Baseline:** Research 3 Version 1, frozen  
**Purpose:** Address the measured context-length limitation and strengthen evaluation reliability without rewriting Version 1 results.

## 1. Version 1 baseline to preserve

Version 1 evaluated 420 fit and 104 validation observations from ArenaHard Coding, Creative Writing, and Math, using 32 clusters, seed 42, and the configured `BAAI/bge-small-en-v1.5` embedding pipeline.

The tokenizer audit found:

- 87/524 queries (16.60%) exceeded 512 tokens.
- Fit split: 68/420 (16.19%).
- Validation split: 19/104 (18.27%).
- Coding had the largest fit-split exceedance rate: 31.69%.

Version 1 remains the baseline. Do not replace its model, tokenizer, configuration, outputs, or reported results.

## 2. Workstream A — Long-context embedding evaluation

### Candidate investigation

Investigate a long-context embedding model as a separate experimental condition. Initial candidates identified during catalogue inspection include:

| Candidate | Advertised context | Dimensions | Approx. model size | License noted in catalogue |
|---|---:|---:|---:|---|
| `jinaai/jina-embeddings-v2-small-en` | 8,192 | 512 | 0.12 GB | Apache 2.0 |
| `jinaai/jina-embeddings-v2-base-en` | 8,192 | 768 | 0.52 GB | Apache 2.0 |
| `nomic-ai/nomic-embed-text-v1.5-Q` | 8,192 | 768 | 0.13 GB | Apache 2.0 |
| `nomic-ai/nomic-embed-text-v1.5` | 8,192 | 768 | 0.52 GB | Apache 2.0 |

These are candidates for verification, not selected replacements. Confirm the exact model artifact, tokenizer behavior, actual supported sequence length, license terms, dependency compatibility, and Kaggle runtime feasibility before using one. Do not choose a model solely from catalogue metadata.

### Controlled comparison

1. Keep the Version 1 BGE-small pipeline unchanged.
2. Run a separate long-context condition using the same observations and split.
3. Record model revision, tokenizer files, maximum sequence length, truncation side, embedding dimensions, dependencies, hardware/runtime, and SHA-256 hashes.
4. Recompute embeddings and clustering under the new model; do not reuse BGE embeddings as if they were equivalent.
5. Preserve fit-only clustering and validation-only evaluation.
6. Compare per-query routing changes, macro accuracy, weighted accuracy, validation cost, and per-dataset performance.
7. Report runtime and memory requirements as operational measurements, separately from routing quality.
8. Attribute differences to the combined embedding-model/context change unless an additional design isolates the context-length effect.

## 3. Workstream B — Stronger evaluation protocol

- Introduce a genuinely held-out test split or an independently sourced evaluation set.
- Prevent test-set use during model selection, threshold selection, or policy tuning.
- Consider multiple fit seeds and report between-seed variability.
- Increase benchmark and task-family coverage where compatible data and licensing permit.
- Preserve dataset-level reporting rather than relying only on pooled accuracy.
- Use paired uncertainty estimates with clearly stated resampling units and limitations.
- Predefine primary metrics and decision criteria before final evaluation.

Repeated resampling of the same validation observations must not be presented as independent external replication.

## 4. Workstream C — Cost and policy audit

- Preserve raw cost observations and document missing, zero, and positive values separately.
- Compare alternative fit-time cost-reference definitions as explicit sensitivity conditions.
- Verify units, normalization, and model-cost provenance.
- Report the quality–cost frontier across λ rather than selecting a single coefficient after inspecting validation results.
- Add routing stability and model-selection frequency analyses.
- Keep cost savings distinct from provider price assumptions and real-world end-to-end expenditure.

## 5. Workstream D — Reproducibility and release engineering

- Maintain immutable experiment configurations and input manifests.
- Record source commit, data provenance, model revisions, tokenizer configuration, environment versions, and random seeds.
- Separate source code, aggregate results, and restricted/raw benchmark data.
- Add automated checks for schema validity, split leakage, tokenizer truncation, result consistency, and manifest hashes.
- Produce a curated release package that excludes model caches, logs, temporary files, and restricted data.
- Preserve the original Version 1 package and hashes.

## 6. Proposed acceptance criteria

Version 2 should not be described as complete until:

- The long-context model and license are verified.
- Raw and effective token lengths are measured on every split.
- The experiment can be reproduced from documented inputs and configuration.
- No fitting or tuning uses the final test set.
- Results include per-dataset metrics, uncertainty intervals, cost, and runtime.
- All model and data limitations are disclosed.
- The final artifact manifest passes integrity checks.

## 7. Claim discipline

Version 2 may support a stronger claim only if the evaluation design supports it. A longer context window alone does not establish better routing. Changes in embedding architecture, representation dimensions, tokenizer behavior, and compute cost are potential confounders and must be acknowledged.

**Version 1 remains closed and unchanged. Version 2 is a new, separately versioned experiment.**
