---
interest: medium
link: https://arxiv.org/abs/2612.23010
next_step: skim
priority: low
slack_ts: '1797569738.227589'
source: cs.DB - Databases
status: unread
title: 'QueEn: Query Enrichment for KV Cache Eviction in Long Reasoning'
---
# QueEn: Query Enrichment for KV Cache Eviction in Long Reasoning
> 原文: [https://arxiv.org/abs/2612.23010](https://arxiv.org/abs/2612.23010)

arXiv:2612.23010v1 Announce Type: new
Abstract: Key-value (KV) cache eviction alleviates the memory bottleneck of long-reasoning inference by selectively retaining important KV pairs. Most eviction methods score each cached KV pair by the attention it receives from the queries of the most recent tokens. However, these scores can undervalue KV pairs that future decoding still needs, since the queries cover only recent context and, under causal masking, each cannot see later tokens in the window. To address these limitations, we propose Query Enrichment (QueEn), a training-free method that refines the queries of the most recent tokens so that each reflects all of them (intra-window refinement), and reuses refined queries from earlier reasoning and the input prompt (cross-context reuse), with additional batch-scalable reuse scheduling, which reduces the peak GPU memory of the reused queries for higher-throughput serving. On three long-reasoning benchmarks, the proposed QueEn consistently outperforms existing eviction methods. Especially on LiveCodeBench, it matches full-KV accuracy with 5.2x less KV memory and 4.1x higher throughput.
