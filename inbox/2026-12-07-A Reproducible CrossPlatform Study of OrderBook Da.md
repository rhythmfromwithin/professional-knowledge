---
interest: medium
link: https://arxiv.org/abs/2612.06326
next_step: skim
priority: medium
slack_ts: '1796629110.877599'
source: cs.DC - Distributed Computing
status: unread
title: A Reproducible, Cross-Platform Study of Order-Book Data Structures in a Low-Latency
  Matching Engine
---
# A Reproducible, Cross-Platform Study of Order-Book Data Structures in a Low-Latency Matching Engine
> 原文: [https://arxiv.org/abs/2612.06326](https://arxiv.org/abs/2612.06326)

arXiv:2612.06326v1 Announce Type: new
Abstract: The limit order book (LOB) is the core data structure of every electronic exchange, yet almost every published comparison reports a single throughput number, on a single machine, for a single workload, and is not reproducible. We present an open, reproducible study. A single price-time-priority matching engine is templated over its book data structure, so identical matching logic, verified by a differential test to emit byte-identical event streams, runs against three implementations: a dense price array indexed by a two-level occupancy bitset, an std::map, and a price-sorted std::vector. A deterministic synthetic order-flow generator provides the workload; per-command latency is measured with an overhead-corrected timestamp counter and summarised with a high-dynamic-range histogram; the whole suite is re-run in continuous integration with a cache simulator. The headline result is a caution about single-machine benchmarks. On a Windows host the bitset book is 10% to 50% faster than std::map; on a Linux/glibc host the ranking inverts and std::map is level or faster. This is mostly an allocator contest: a pooled node allocator recovers 20% to 100% of the Windows gap. Two findings hold on both hosts: the sorted vector's O(L) level insert/erase makes it 1.5x to 6x slower on a deep book with tail latency in the tens of microseconds, and the bitset book's cost, especially its tail, is flat across book width and order-flow churn. Against a third-party open-source engine (OCI liquibook), fed the identical stream and verified to produce identical trades, our engine is 1.6x to 2.4x faster with a 3x to 5x tighter tail on the Windows host. All code, data, scripts and CI configuration are public at https://github.com/Rakshitha-Ireddi/Lob-matching-engine
