---
interest: medium
link: https://arxiv.org/abs/2612.06456
next_step: skim
priority: high
slack_ts: '1796629113.904309'
source: cs.CL - Computation and Language (NLP)
status: unread
title: 'Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of
  Retrieved Triples'
---
# Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of Retrieved Triples
> 原文: [https://arxiv.org/abs/2612.06456](https://arxiv.org/abs/2612.06456)

arXiv:2612.06456v1 Announce Type: new
Abstract: In claim verification, retrieval-augmented generation (RAG) reduces hallucination by supplying external context, but the retrieved evidence is combined inside the model's generation, so each fact's influence on the verdict is not represented, and a verdict is returned even when the evidence is weak or conflicting. We study whether structuring that evidence as a knowledge graph (KG) of atomic facts and explicitly modeling each fact's contribution can improve the factual consistency of large language models (LLMs).
We propose Evidential Graph Reasoning, a Dempster-Shafer reasoner over knowledge-graph triples that (i) attributes graded support and refutation to each fact, (ii) fuses them through compositional soft-logic operators, and (iii) abstains and defers when the fused mass supports no verdict. The aggregation is an explicit computation, so each fact's contribution to the outcome is inspectable rather than inferred.
Across AVeriTeC and PubHealth, with three language models, we find a retrieval-binding boundary: symbolic fusion improves accuracy over a strong no-retrieval baseline only when retrieved triples carry directional signal. High neutral-triple rates and, retrospectively, wrong-signed evidence explain when this advantage disappears.
