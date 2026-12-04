---
interest: medium
link: https://arxiv.org/abs/2612.00247
next_step: skim
priority: low
slack_ts: '1796345274.315089'
source: cs.DB - Databases
status: unread
title: 'Beyond Standalone Indexes: A Pairing Paradigm for Approximate Nearest Neighbor
  Search'
---
# Beyond Standalone Indexes: A Pairing Paradigm for Approximate Nearest Neighbor Search
> 原文: [https://arxiv.org/abs/2612.00247](https://arxiv.org/abs/2612.00247)

arXiv:2612.00247v1 Announce Type: new
Abstract: Similarity search is a core database operation, and large-scale deployments rely on approximate nearest neighbor search (ANNS) methods from four main families: graph, quantization, hashing, and tree methods. Each family offers distinct recall--search--construction trade-offs. Prior evaluations provide limited insight into how the results of different ANNS methods relate, or how stable they remain across datasets and parameter choices. Motivated by these gaps, we conduct an empirical study of representative ANNS methods on 20 real-world datasets that reveals substantial behavioral differences between methods and complementarity between their results. Guided by these observations, we investigate the effectiveness of combining ANNS results from different methods, and systematically compare the performance of ANNS index pairings against standalone methods. We demonstrate that index pairings attain accuracy comparable to, and often exceeding, that of tuned standalone indices under identical search and construction latency budgets, limiting the need for per-dataset parameter tuning. Furthermore, we demonstrate that shared vector storage substantially reduces storage overhead and improves query efficiency, with limited impact on construction time.
