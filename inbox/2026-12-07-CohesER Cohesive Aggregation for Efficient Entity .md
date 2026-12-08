---
interest: medium
link: https://arxiv.org/abs/2612.06806
next_step: skim
priority: low
slack_ts: '1796726422.534929'
source: cs.DB - Databases
status: unread
title: 'CohesER: Cohesive Aggregation for Efficient Entity Resolution'
---
# CohesER: Cohesive Aggregation for Efficient Entity Resolution
> 原文: [https://arxiv.org/abs/2612.06806](https://arxiv.org/abs/2612.06806)

arXiv:2612.06806v1 Announce Type: new
Abstract: Entity resolution (ER) partitions noisy records into clusters of distinct real-world objects. Standard pipelines first group candidates into blocks and then run a matcher inside each block. Because candidate pairs grow quadratically with block size, calling pretrained or large language models (PLMs or LLMs) during matching dominates runtime and API cost, while existing batching methods still pass every blocked record to the model. Vector blockers already map each record to a cached embedding whose cosine similarities build a weighted block-graph where duplicates form dense subgraphs weakly linked to other entities. CohesER adds a general Pre-Matching layer that contracts clear duplicate subgraphs into single medoid super-records of fixed token length before any model call. Because contraction is irreversible, we prove exact cohesive decomposition NP-complete and propose the $\alpha$-Core-Clique (ACC) with a Top-Down Decomposition over an adaptive Median Absolute Deviation (MAD) floor per block. CohesER then resolves the quotient graph via a Question Selection Strategy (QSS) that greedily batches connected undecided pairs. Across nine benchmarks, Pre-Matching accelerates four PLM and LLM matchers by $4.9\times$ to $6.6\times$, and CohesER achieves top mean clustering accuracy at $1.6\times$ to $16.1\times$ lower API cost and $2.8\times$ to $24.4\times$ faster runtime than leading in-context clustering methods.
