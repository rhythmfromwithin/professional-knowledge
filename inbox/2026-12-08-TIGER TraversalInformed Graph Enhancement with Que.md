---
interest: medium
link: https://arxiv.org/abs/2612.08964
next_step: skim
priority: low
slack_ts: '1796911582.909219'
source: cs.DB - Databases
status: unread
title: 'TIGER: Traversal-Informed Graph Enhancement with Query-Adaptive Search for
  OOD Vector Queries'
---
# TIGER: Traversal-Informed Graph Enhancement with Query-Adaptive Search for OOD Vector Queries
> 原文: [https://arxiv.org/abs/2612.08964](https://arxiv.org/abs/2612.08964)

arXiv:2612.08964v1 Announce Type: new
Abstract: Graph-based approximate nearest-neighbor search (ANNS) suffers substantial performance degradation when query vectors are out-of-distribution (OOD) - from a distribution different from that of the base vectors - as commonly occurs in cross-modal retrieval. Existing methods use historical queries to enhance graph indexes but rely primarily on structural criteria, overlooking actual graph traversal behavior and opportunities to optimize online search. We propose TIGER, a traversal-informed approach that exploits historical queries for both graph indexing and online search. We observe that, even for OOD queries, some nearest neighbors are readily reachable, while finding others accounts for much of the search cost. Thus, we develop a traversal-guided connectivity enhancement technique that identifies and bridges easily reachable and difficult-to-reach nearest neighbors by replaying the search processes. We further develop a utility-based edge selection technique that retains high-utility edges based on their observed contribution to search. For online search, we introduce query-adaptive search-state initialization using the nearest neighbors of similar historical queries, together with a distance cutoff and a progress-based stopping rule to reduce unnecessary graph exploration. Extensive experiments on large-scale real-world datasets demonstrate that TIGER significantly improves the efficiency and accuracy. At Recall@100 of 0.95, TIGER achieves up to 2.3$\times$ the query throughput of state-of-the-art OOD methods and 5.7$\times$ that of HNSW, while maintaining comparable index size and comparable or lower indexing time.
