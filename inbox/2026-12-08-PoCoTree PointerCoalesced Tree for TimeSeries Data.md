---
interest: medium
link: https://arxiv.org/abs/2612.08324
next_step: skim
priority: low
slack_ts: '1796813615.265549'
source: cs.DB - Databases
status: unread
title: 'PoCo-Tree: Pointer-Coalesced Tree for Time-Series Databases'
---
# PoCo-Tree: Pointer-Coalesced Tree for Time-Series Databases
> 原文: [https://arxiv.org/abs/2612.08324](https://arxiv.org/abs/2612.08324)

arXiv:2612.08324v1 Announce Type: new
Abstract: Indexes are fundamental to efficient data access, and their storage efficiency becomes increasingly important as data volumes grow. While various techniques have been proposed to reduce index storage overhead, they primarily focus on index keys through data compression and learned models. However, these techniques do not directly address the storage overhead of pointers connecting index nodes. Unlike keys, which exhibit patterns that can be exploited for compression or modeling, pointers typically represent arbitrary page locations and are less amenable to such techniques.
In this work, we present PoCo-Tree, a new index design that reduces pointer storage overhead by grouping physically contiguous pages into blocks and replacing individual page pointers with a single block pointer. This pointer coalescing frees space for additional keys, increasing node fan-out while preserving page-level I/O. We further introduce two optimization techniques, dynamic block sizing and adaptive redistribution, to improve space utilization at both the block and page levels. Our evaluation across diverse datasets and workloads shows that PoCo-Tree achieves up to 1.9x and 9.5x higher throughput, and 3.1x and 20.5x smaller index footprints, compared with an optimized B-Tree and state-of-the-art learned indexes, respectively.
