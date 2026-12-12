---
interest: medium
link: https://arxiv.org/abs/2612.13750
next_step: skim
priority: high
slack_ts: '1797085829.478829'
source: cs.CL - Computation and Language (NLP)
status: unread
title: 'FineSum: Compact LLM Adaptation for Enterprise Issue Summarization and KB
  Retrieval'
---
# FineSum: Compact LLM Adaptation for Enterprise Issue Summarization and KB Retrieval
> 原文: [https://arxiv.org/abs/2612.13750](https://arxiv.org/abs/2612.13750)

arXiv:2612.13750v1 Announce Type: new
Abstract: Enterprise technical support logs are noisy, multi-authored, and verbose, substantially degrading retrieval and triage systems that depend on clean diagnostic signals. We propose FineSum, a compact 8B-parameter LLM trained via distillation from a LLaMA-3.3-70B-Instruct teacher using teacher-generated one-sentence summaries, requiring no human-written training summaries. The distillation targets a strict output contract: every summary is constrained to a single sentence, must preserve exact error codes and component identifiers, and must be PII-free. Under FineSurE evaluation, FineSum closely matches the teacher's factuality while substantially improving conciseness over instruction-tuned 8B baselines. In a 300-case evaluation across 15 issue categories, domain experts observed no PII in the outputs and measured 96.1% entity recall. In a real enterprise case-to-KB retrieval task, augmenting raw case descriptions with FineSum summaries improves Recall@3 by up to 3.5 points on BM25 (p < 0.001) without changing the underlying retriever, index, or ranking model; the corresponding gains on the dense NV-Embed retriever are small and not statistically significant, so the demonstrated benefit is specific to lexical retrieval in this setting. These results support teacher-supervised adaptation of compact LLMs as a practical and deployment-efficient normalization step for enterprise support workflows.
