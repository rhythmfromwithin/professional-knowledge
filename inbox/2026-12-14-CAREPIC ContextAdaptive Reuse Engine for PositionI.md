---
interest: medium
link: https://arxiv.org/abs/2612.17357
next_step: skim
priority: low
slack_ts: '1797255487.100519'
source: cs.DB - Databases
status: unread
title: 'CARE-PIC: Context-Adaptive Reuse Engine for Position-Independent KV Caching'
---
# CARE-PIC: Context-Adaptive Reuse Engine for Position-Independent KV Caching
> 原文: [https://arxiv.org/abs/2612.17357](https://arxiv.org/abs/2612.17357)

arXiv:2612.17357v1 Announce Type: new
Abstract: Position-independent caching (PIC) accelerates large language model serving by compiling reusable context chunks once and assembling their key-value (KV) caches on demand. This suits retrieval-augmented generation, where requests reuse overlapping documents in different orders. However, PIC introduces context staleness: independently compiled chunks encode local positions, so linked caches suffer positional misalignment and repeated position-zero attention sinks. Prior link-time repair engines differ only in which tokens they recompute, yet all assemble every cached chunk regardless of relevance to the query. A request therefore retains context the model does not need: in our workloads, 74-94% of chunks are irrelevant to the query. Repair cannot remove this dilution, the spread of attention over keys the query does not need, and full assembly pins resident KV at the full context size. We propose CARE-PIC (Context-Adaptive Reuse Engine for Position-Independent Caching), a link-time engine that decides which cached chunks to reuse before repairing them. At the coarse chunk level, it ranks cached chunks against the query with a lightweight encoder and keeps the highest-ranked whole chunks within a token budget, in their original order. At the fine-grained token level, it repairs only the survivors, recomputing their leading tokens under correct global positions. Resident KV and downstream attention then scale with the retained chunks, not the full context. CARE-PIC preserves 94.6% of full-recompute QA-F1 at a 4.25x time-to-first-token (TTFT) speedup and 40.5% of full-context KV across four question-answering workloads and three models. Relative to EPIC-128, the strongest repair-only baseline, it cuts TTFT by 25% with less than half the resident KV at matched quality, and a matched random control attributes +9.18 QA-F1 points to relevance ranking, not to shortening the context.
