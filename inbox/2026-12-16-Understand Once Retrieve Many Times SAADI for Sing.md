---
interest: medium
link: https://arxiv.org/abs/2612.23014
next_step: skim
priority: low
slack_ts: '1797569739.687029'
source: cs.DB - Databases
status: unread
title: 'Understand Once, Retrieve Many Times: SAADI for Single-Pass Retrieval of Distributed
  Evidence in Long Documents'
---
# Understand Once, Retrieve Many Times: SAADI for Single-Pass Retrieval of Distributed Evidence in Long Documents
> 原文: [https://arxiv.org/abs/2612.23014](https://arxiv.org/abs/2612.23014)

arXiv:2612.23014v1 Announce Type: new
Abstract: Long-document retrieval is challenging when relevant evidence is spread across distant passages or multiple hops especially under a limited retrieval budget. Single-pass top-k retrievers have predictable compute and latency at query time, whereas agentic systems pursue higher recall by reading a document over several steps. We move progressive document understanding to index time so that a single-pass top-k retriever can use it without query-time LLM calls or adaptive trajectories. SAADI(Stateful Accumulation of Document Information) builds a query-agnostic document state with one state-update call per chunk, using an active-entity memory and a hierarchical summary of the prefix. The original chunks remain the retrieval and evidence units. At query time, auxiliary memory and summary scores are fused with a sparse or dense base retriever in a single top-k pass. Index-time calls, including summary folds, are fixed before any query arrives and are at most 1.25 per chunk in the default configuration; per-call context grows only logarithmically with document length, and appended chunks extend the state without rebuilding it. Across four datasets and five retrievers, SAADI improves HR@10 over its base retriever by 0.3 to 12.4 points (1.1 to 4.0 under BM25), ranks first or second in 34 of 40 dataset-retriever-depth cells, and is ahead of agentic retrievers in 16 of 20 pairs at comparable average evidence exposure. Gains persist to 256K-token contexts and across evidence-hop counts. After a break-even number of queries per document, agentic query-time costs exceed SAADI's one-time construction cost. Ablations show that the entity-memory and summary signals each improve retrieval, and that fusing both is best in every setting. Thus document-level connections behind distributed and multi-hop evidence can be established once at index time, at a cost known before the first query.
