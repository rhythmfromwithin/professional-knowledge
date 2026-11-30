---
interest: medium
link: https://arxiv.org/abs/2611.35522
next_step: skim
priority: low
slack_ts: '1796024660.291699'
source: cs.DB - Databases
status: unread
title: 'RedMem-Store: Characterizing and Optimizing Storage Engine for LLM User Memory
  at Production Scale'
---
# RedMem-Store: Characterizing and Optimizing Storage Engine for LLM User Memory at Production Scale
> 原文: [https://arxiv.org/abs/2611.35522](https://arxiv.org/abs/2611.35522)

arXiv:2611.35522v1 Announce Type: new
Abstract: Memory systems enable LLM applications to personalize question answering, recommendation, and semantic search using information retained from previous interactions. At RedNote, a global social networking platform serving 400 million users, the workload is heavily skewed: the vast majority of users hold only a few memories and often remain idle. Existing memory frameworks store memories in general-purpose vector databases, posing a fundamental scalability dilemma: isolating each user incurs prohibitively high storage overhead, whereas pooling all users into a shared index significantly increases query I/Os to the global corpus rather than the target user's data. We present RedMem-Store, a storage engine for production-scale user memory that resolves this dilemma through a virtual collection abstraction, providing logical per-user isolation over physically shared storage. This design eliminates per-user fixed storage overhead while keeping memory usage proportional to active users and confining each request's I/O to individual user data. Specifically, RedMem-Store incorporates three novel designs: 1) an access-aware virtual collection layout to locate active users in memory and read only required disk blocks, 2) user-batched in-place updates to coalesce small writes and amortize update I/Os, and 3) in-collection hybrid retrieval to filter vectors and search keywords over shared ordinals, deferring the read of texts in users' memory to mitigate unnecessary I/Os. Across production-scale workloads, RedMem-Store preserves P99 query latency at about 1ms regardless of the number of users. Compared with Qdrant and Milvus, RedMem-Store reduces P50 query latency by up to 25.8X and 14.8X, respectively. RedMem-Store has been deployed and served 400 million users stably for several months, significantly reducing the hardware cost of RedNote's production memory service by over 90%.
