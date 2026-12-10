---
interest: medium
link: https://arxiv.org/abs/2612.12453
next_step: skim
priority: medium
slack_ts: '1796911587.828989'
source: cs.DC - Distributed Computing
status: unread
title: 'TailSafe: Avoiding Conditional-Tail Loss in User-Level Differentially Private
  HPC Job Traces'
---
# TailSafe: Avoiding Conditional-Tail Loss in User-Level Differentially Private HPC Job Traces
> 原文: [https://arxiv.org/abs/2612.12453](https://arxiv.org/abs/2612.12453)

arXiv:2612.12453v1 Announce Type: new
Abstract: Historical high-performance computing (HPC) job traces support runtime prediction and scheduling research, but releasing them can expose repeated user behavior. For this reason, we study a reusable synthetic job-history release under differential privacy. We show that privacy alone does not ensure preserving conditional runtime information required by predictive backfill scheduling. In the histogram pipeline, the conventional $3\sigma$ post-noise threshold is large relative to sparse long-runtime cells and systematically reduces high-quantile coverage across nine HPC traces. This loss increases reservation violations in EASY backfilling. For instance, at $q=0.99$, the median reservation-violation rate is $0.334$ with the conventional release, compared with $0.015$ for the confidential history. To address this issue, we introduce TailSafe, a threshold-free post-processing method that retains non-negative noisy counts and controls output size using an already-private noisy total. TailSafe preserves the same user-level $\varepsilon$ guarantee and privacy budget, maintains high-quantile coverage, and reduces the median reservation-violation rate to $0.000$ at $q=0.99$, where predictions are largely capped at requested walltimes. The same failure pattern remains visible with a learned runtime predictor. These results show that post-processing for private HPC trace release should be evaluated against the downstream conditional information it must preserve, rather than by whole-distribution similarity alone.
