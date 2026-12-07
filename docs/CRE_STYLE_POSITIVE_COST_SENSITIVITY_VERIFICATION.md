# CRE-Style Comparator: Positive-Cost Sensitivity Verification

**Status:** Read-only artifact consistency verification passed  
**Scope:** Original CRE-style offline comparator versus the positive-cost-only fit-cost sensitivity run  
**Evaluation split:** 104 validation rows; no frozen test data used

## 1. Integrity and comparability

The independent comparison script passed all checks:

- Both runs use 420 fit rows, 104 validation rows, and 32 clusters.
- Model lists and lambda grids match.
- Fit-cluster sizes match.
- Fit, validation, and configuration hashes match.
- Both per-query CSV files contain 104 rows.
- Validation row identities and ordering match.

This establishes that the sensitivity comparison used the same underlying fit/validation inputs and configuration. The positive-cost-only run changes the fit-time cost estimation rule; it does not replace or modify the original comparator artifacts.

## 2. Cluster-selection changes

Across 32 clusters and 8 lambda values (256 cluster–lambda decisions), exactly four selections changed, affecting three distinct clusters:

| Lambda | Cluster | Original selection | Positive-cost-only selection |
|---:|---:|---|---|
| 0.01 | 23 | Qwen3 Thinking | DeepSeek R1 |
| 0.03 | 23 | Qwen3 Thinking | DeepSeek R1 |
| 0.10 | 5 | Qwen3 Thinking | Kimi K2 |
| 1.00 | 30 | Qwen3 | DeepSeek V3.1 Terminus |

Validation occupancy of the affected clusters:

| Cluster | Validation rows |
|---:|---:|
| 5 | 8 |
| 23 | 1 |
| 30 | 0 |

The cluster 30 selection change has no validation-row effect because that cluster has no validation occupancy.

## 3. Validation-level effects

| Lambda | Routes changed | Scores changed | Recorded-cost values changed |
|---:|---:|---:|---:|
| 0.00 | 0 | 0 | 0 |
| 0.01 | 1 | 0 | 1 |
| 0.03 | 1 | 0 | 1 |
| 0.10 | 8 | 5 | 8 |
| 0.30 | 0 | 0 | 0 |
| 1.00 | 0 | 0 | 0 |
| 3.00 | 0 | 0 | 0 |
| 10.00 | 0 | 0 | 0 |

At lambda 0.10, the eight changed routes comprise seven coding rows and one math row. No creative-writing row changes. Dataset mean-score deltas (positive-cost-only minus original) are:

| Dataset | Rows | Mean-score delta | Rows with changed scores |
|---|---:|---:|---:|
| ArenaHard coding | 35 | -0.042857143 | 4 |
| ArenaHard creative writing | 35 | 0.000000000 | 0 |
| ArenaHard math | 34 | +0.014705882 | 1 |

## 4. Metric reconciliation at lambda 0.10

| Metric | Original | Positive-cost-only | Difference |
|---|---:|---:|---:|
| Macro accuracy | 0.700840336134 | 0.691456582633 | -0.009383753501 |
| Sample-weighted accuracy | 0.701923076923 | 0.692307692308 | -0.009615384615 |
| Total validation cost (USD) | 0.30756265 | 0.21580865 | -0.09175400 |
| Average cost/query (USD) | 0.002957333173 | 0.002075083173 | -0.000882250000 |

The lambda 0.10 sensitivity run therefore records lower validation cost alongside lower aggregate validation accuracy. This is a validation-set sensitivity result, not evidence of a statistically significant or independently tested performance difference.

## 5. Interpretation and limitations

- The positive-cost-only sensitivity changes the fit-time model cost estimates by excluding zero-cost fit observations. Validation costs remain the recorded validation costs, including zero values.
- The comparison is isolated to the cost-estimation sensitivity; inputs, row ordering, model set, lambda grid, cluster count, and fit-cluster sizes were verified identical.
- The comparator is a simplified CRE-style cluster cost comparator, **not a reproduction of CRE-Router**.
- Cost values are stored usage-cost estimates, not independently verified invoices or current provider prices.
- The validation set was used for this sensitivity analysis. Do not describe these results as frozen-test performance or use the frozen test set for this comparator.
- The consistency script completed read-only and all assertions against the audit claims passed.

## 6. Reproducibility record

Local audit artifacts remain in:

- Original run: `D:\Research3\cost_accuracy_study\cre_style_comparator\`
- Positive-cost-only run: `D:\Research3\cost_accuracy_study\cre_style_comparator_positive_cost_sensitivity\`
- Detailed local audit: `D:\Research3\cost_accuracy_study\research3_finalization\POSITIVE_COST_SENSITIVITY_AUDIT.md`

This GitHub note records the verified comparison findings. It does not publish the local JSON/CSV result files or modify the experiment outputs.
