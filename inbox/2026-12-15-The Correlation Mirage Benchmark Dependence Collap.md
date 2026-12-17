---
interest: medium
link: https://arxiv.org/abs/2612.19047
next_step: skim
priority: high
slack_ts: '1797485420.913109'
source: cs.CL - Computation and Language (NLP)
status: unread
title: 'The Correlation Mirage: Benchmark Dependence Collapses for Top-Performing
  LLMs'
---
# The Correlation Mirage: Benchmark Dependence Collapses for Top-Performing LLMs
> 原文: [https://arxiv.org/abs/2612.19047](https://arxiv.org/abs/2612.19047)

arXiv:2612.19047v1 Announce Type: new
Abstract: Standard approaches to benchmark redundancy rely on Spearman correlation, which implicitly treats dependence as uniform across the performance spectrum. Using copula-based dependence modeling on 4,497 models (779 deduplicated models; 714 unique base-model families) from the Open LLM Leaderboard v2, we show this assumption fails dramatically: benchmark pairs correlating at rho\_S > 0.73 show near-zero or reversed ranking agreement among top-performing models, with conditional Spearman reductions of up to 97% findings that hold after cluster-robust inference at the base-model-family level (>=96% bootstrap stability for two of three headline pairs, Delta BIC CIs entirely above zero). The mechanism is non-Gaussian dependence structure: 47% of benchmark pairs follow copula families with zero asymptotic tail dependence despite strong bulk association (Delta BIC up to 585), confirmed by nonparametric validation requiring no parametric assumptions. We validate across BenchPress (316 benchmarks; signal strengthens with sample size) and kensho/WILD (27 benchmarks, 65 independent-organization models; 38% Frank prevalence), and demonstrate that no scalar dependence measure Spearman, distance correlation, or mutual information can detect the tail decomposition. In plain terms: a model ranked first on one benchmark but last on another is not unusual among frontier models precisely the ones practitioners are deploying.
