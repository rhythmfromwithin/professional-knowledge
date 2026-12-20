---
interest: medium
link: https://arxiv.org/abs/2612.25238
next_step: skim
priority: low
slack_ts: '1797741472.213529'
source: cs.DB - Databases
status: unread
title: 'MCHRAG: Multi-Centroid Hierarchical Indexing for Efficient Incremental RAG'
---
# MCHRAG: Multi-Centroid Hierarchical Indexing for Efficient Incremental RAG
> 原文: [https://arxiv.org/abs/2612.25238](https://arxiv.org/abs/2612.25238)

arXiv:2612.25238v1 Announce Type: new
Abstract: Retrieval-Augmented Generation (RAG) over dynamically growing long-text corpora demands indexing mechanisms that are both efficient and update-friendly. Prior graph- and hierarchy-augmented RAG systems often rely on LLM-based summarization or entity-relation extraction during indexing and maintenance, incurring high construction latency and substantial token cost. We propose MCHRAG, a hierarchical semantic routing framework based on a Multi-Centroid Routing Tree designed for streaming updates. MCHRAG first partitions embeddings into coarse hash buckets via hyperplane locality-sensitive hashing, then builds a coarse-to-fine routing hierarchy in the embedding space, where each tree node (including leaf buckets) is represented by a small set of vector prototypes with radius constraints. Both retrieval and incremental insertion follow the same top-down routing to select a small set of leaf buckets, followed by exact similarity reranking within routed candidates, enabling bounded candidate size with high recall. By eliminating LLM-dependent indexing and maintenance, MCHRAG achieves zero indexing and update token consumption while substantially reducing construction and update latency. Extensive experiments on long-context and multi-document QA benchmarks show that MCHRAG matches or improves retrieval quality, especially recall under distractor-heavy settings, with significantly lower build and update costs.
