# Research 3 — Version 1: Cost–Accuracy Evaluation of a Lightweight LLM Router

**Status:** Completed experiment; documented release candidate  
**Evaluation scope:** 420 fit observations and 104 source-validation observations  
**Upstream benchmark:** [LLMRouterBench](https://github.com/ynulihao/LLMRouterBench)  
**Upstream commit:** `811df08b1b37646064eeb8cb6acfd498bf99885a`

## Abstract

This study evaluates a lightweight cluster-based LLM routing policy under a cost–accuracy objective using a CRE-style offline comparator. The experiment fits clustering on the training observations, assigns validation observations to the nearest fitted cluster, and evaluates a grid of cost-penalty coefficients. A positive-cost sensitivity analysis examines the effect of excluding zero-cost observations from the *fit-time model cost reference*.

The main observed result is a cost–accuracy trade-off. At \(\lambda=0.1\), the positive-cost sensitivity policy reduced validation cost by approximately 29.83% relative to the standard comparator, while observed macro accuracy decreased by approximately 0.94 percentage points. A paired bootstrap interval for the accuracy difference crossed zero; the paired cost-saving interval remained above zero.

These findings are conditional on the evaluated data, fitted policies, and configured embedding pipeline. There is no frozen test set, and the results do not establish external generalization or production performance.

## Research question

How does a lightweight cluster-based routing policy trade off response quality and inference cost as the cost penalty changes, and how sensitive are those results to the treatment of zero-cost observations when estimating fit-time model costs?

## Experimental design

### Data and split

| Item | Value |
|---|---:|
| Training / fit observations | 420 |
| Source-validation observations | 104 |
| Total observations audited | 524 |
| Datasets | ArenaHard Coding, Creative Writing, Math |
| Clusters | 32 |
| Random seed | 42 |
| Candidate models | 13 |
| Cost-penalty grid | 0, 0.01, 0.03, 0.1, 0.3, 1, 3, 10 |

Dataset counts:

| Dataset | Fit | Validation |
|---|---:|---:|
| arenahard_coding | 142 | 35 |
| arenahard_creative_writing | 140 | 35 |
| arenahard_math | 138 | 34 |

Clustering is fitted on the fit observations only. Validation observations are assigned to their nearest fit cluster and are used for evaluation, not fitting. The validation set is not a frozen test set.

### Objective and metric

The routing objective is:

\[
(1-\text{accuracy}) + \lambda \cdot \text{normalized cost}
\]

Macro accuracy is the equal-weight average of the three dataset-level mean scores. It is not the pooled row-level mean. Weighted accuracy is reported separately.

### Embedding and runtime

- Embedding model: `BAAI/bge-small-en-v1.5`
- Embedding dimensions: 384
- Runtime: FastEmbed 0.9.1 and ONNX Runtime 1.31.1
- Embedding service: local OpenAI-compatible endpoint
- Model weights were loaded from the local cached model snapshot.
- The upstream source checkout was pinned to commit `811df08b1b37646064eeb8cb6acfd498bf99885a`.

The working Kaggle scripts adapt paths and imports for the notebook environment. The original persistent input scripts were preserved rather than overwritten.

## Main results

### Standard comparator

| λ | Macro accuracy | Weighted accuracy | Validation cost (USD) | Average cost/query (USD) |
|---:|---:|---:|---:|---:|
| 0 | 75.4342% | 75.4808% | 2.712736 | 0.026084 |
| 0.01 | 69.5658% | 69.7115% | 0.742626 | 0.007141 |
| 0.03 | 69.0896% | 69.2308% | 0.504555 | 0.004851 |
| 0.1 | 70.0840% | 70.1923% | 0.307563 | 0.002957 |
| 0.3 | 70.1541% | 70.1923% | 0.191967 | 0.001846 |
| 1 | 72.1008% | 72.1154% | 0.124180 | 0.001194 |
| 3 | 72.5770% | 72.5962% | 0.114534 | 0.001101 |
| 10 | 73.5294% | 73.5577% | 0.115841 | 0.001114 |

### Positive-cost sensitivity

In this sensitivity, zero-cost observations are excluded when calculating fit-time mean costs for models. Validation costs are not changed and continue to include recorded zero-cost observations.

| λ | Macro accuracy | Weighted accuracy | Validation cost (USD) | Average cost/query (USD) |
|---:|---:|---:|---:|---:|
| 0 | 75.4342% | 75.4808% | 2.712736 | 0.026084 |
| 0.01 | 69.5658% | 69.7115% | 0.741009 | 0.007125 |
| 0.03 | 69.0896% | 69.2308% | 0.502938 | 0.004836 |
| 0.1 | 69.1457% | 69.2308% | 0.215809 | 0.002075 |
| 0.3 | 70.1541% | 70.1923% | 0.191967 | 0.001846 |
| 1 | 72.1008% | 72.1154% | 0.124180 | 0.001194 |
| 3 | 72.5770% | 72.5962% | 0.114534 | 0.001101 |
| 10 | 73.5294% | 73.5577% | 0.115841 | 0.001114 |

### Observed trade-off at λ = 0.1

| Metric | Standard | Positive-cost sensitivity |
|---|---:|---:|
| Macro accuracy | 70.0840% | 69.1457% |
| Weighted accuracy | 70.1923% | 69.2308% |
| Validation cost | $0.307563 | $0.215809 |

- Macro-accuracy difference: −0.9384 percentage points.
- Absolute validation-cost saving: approximately $0.091754.
- Relative validation-cost saving: approximately 29.83%.
- The two policies selected different models for 8 of 104 validation observations at this coefficient.

This is an observed trade-off on this validation sample, not proof that the positive-cost policy is generally superior.

## Paired uncertainty analysis at λ = 0.1

The paired bootstrap used 20,000 replicates with seed 42. Rows were resampled within each dataset, preserving the three dataset groups and their observed sizes.

### Accuracy difference

- Observed macro-accuracy difference (positive-cost minus standard): −0.009384, or −0.9384 percentage points.
- 95% percentile interval: −3.796 to +1.471 percentage points.
- The interval crosses zero; this sample does not establish a statistically distinguishable accuracy reduction.

Per-dataset observed differences:

| Dataset | Standard | Positive-cost | Difference |
|---|---:|---:|---:|
| Coding | 0.728571 | 0.685714 | −0.042857 |
| Creative writing | 0.785714 | 0.785714 | 0 |
| Math | 0.588235 | 0.602941 | +0.014706 |

### Cost saving

- Observed absolute saving: approximately $0.091754.
- 95% paired-bootstrap interval for absolute saving: approximately $0.028185 to $0.168312.
- 95% interval for relative saving: approximately 11.35% to 44.69%.
- Bootstrap proportion with positive savings: 0.99915.

The cost interval is conditional on the observed validation sample and fitted policies. Neither bootstrap establishes external generalization.

## BGE tokenizer context-length audit

A separate read-only audit measured full query lengths using the cached BGE tokenizer. One independent tokenizer copy had truncation disabled; another applied right truncation at 512 tokens. Counts include tokenizer special tokens.

| Measurement | Fit | Validation |
|---|---:|---:|
| Queries | 420 | 104 |
| Queries exceeding 512 tokens | 68 (16.19%) | 19 (18.27%) |
| Mean raw tokens | 352.33 | 389.62 |
| Mean retained tokens | 180.84 | 186.87 |
| Maximum raw query length | 6,699 | 6,235 |

Across both splits, 87 of 524 queries (16.60%) exceeded the 512-token limit. The audit counted 93,112 raw tokens beyond the retained sequences across all observations.

| Split | Dataset | Queries | Exceeding 512 | Rate |
|---|---|---:|---:|---:|
| Fit | Coding | 142 | 45 | 31.69% |
| Fit | Creative writing | 140 | 9 | 6.43% |
| Fit | Math | 138 | 14 | 10.14% |
| Validation | Coding | 35 | 8 | 22.86% |
| Validation | Creative writing | 35 | 7 | 20.00% |
| Validation | Math | 34 | 4 | 11.76% |

**Interpretation:** Version 1 evaluates the configured BGE-small pipeline, not full-text embeddings for every observation. Queries longer than 512 tokens are right-truncated. This may affect query representations and routing decisions. The audit measures exposure to truncation; it does not measure the causal effect of truncation on routing accuracy or cost.

## Limitations and claim boundaries

1. **Validation-only evidence:** There is no frozen test set. Results are not test performance.
2. **Limited data coverage:** Three benchmark subsets and one fit/validation protocol do not establish broad generalization.
3. **Tokenizer truncation:** 16.60% of the combined observations exceed BGE's 512-token limit.
4. **Conditional bootstrap:** Confidence intervals are conditional on the observed datasets and fitted policies; they do not capture all sources of experimental uncertainty.
5. **Sensitivity interpretation:** The positive-cost analysis changes the fit-time cost reference. It is a sensitivity analysis, not a universally preferable cost-estimation rule.
6. **No production claim:** The offline evaluation does not establish end-to-end production latency, reliability, or operational performance.
7. **No exact-reproduction claim:** This is a Kaggle-adapted, offline CRE-style comparator experiment using a pinned upstream source revision; it should not be described as an exact reproduction of every upstream CRE-Router result.

## Reproducibility and artifact status

The Version 1 Kaggle release package was checked using an explicit 26-file allowlist. The reported final verification passed 15 of 15 checks, including all 26 SHA-256 file-hash checks, report/roadmap disclosures, tokenizer-audit totals, and parsing of five primary result/evidence JSON files.

The curated manifest and complete working artifacts remain in the Kaggle workspace. This GitHub documentation publication contains the report, roadmap, and tokenizer-audit summary files; it does not imply that all Kaggle experiment artifacts or source datasets have been uploaded here.

## Conclusion

The experiment shows a measurable cost–accuracy trade-off under the configured offline routing protocol. At λ = 0.1, the positive-cost sensitivity reduced observed validation cost by about 29.83%, with an observed macro-accuracy difference of −0.94 percentage points. The paired accuracy interval crossed zero, while the cost-saving interval remained above zero.

The appropriate conclusion is narrow: the positive-cost sensitivity produced lower observed validation cost on this sample, with uncertain accuracy impact. The BGE context-length audit adds an important limitation: 16.60% of queries were longer than the model's 512-token input limit. These results motivate a controlled long-context comparison in Version 2; they do not justify retroactively changing Version 1.

## Citation

Shaik Jouzia Afreen H. *Research 3: Cost–Accuracy Evaluation of a Lightweight LLM Router, Version 1.* Research repository: https://github.com/jouzia/llm-router-transfer-study
