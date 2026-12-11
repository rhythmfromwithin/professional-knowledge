---
interest: medium
link: https://arxiv.org/abs/2612.15633
next_step: skim
priority: low
slack_ts: '1797000143.033129'
source: cs.CR - Cryptography and Security
status: unread
title: 'When Correct Access Control Over-Delivers: A Case Study on Measuring Information-Type
  Exposure in LLM-Based Document Retrieval'
---
# When Correct Access Control Over-Delivers: A Case Study on Measuring Information-Type Exposure in LLM-Based Document Retrieval
> 原文: [https://arxiv.org/abs/2612.15633](https://arxiv.org/abs/2612.15633)

arXiv:2612.15633v1 Announce Type: new
Abstract: Document-level access control may authorize retrieval while exposing information beyond a recipient's permissions, as access decisions apply to entire documents rather than individual information types. We study this over-delivery in a large language model (LLM) retrieval system governed by a deterministic Contextual Integrity (CI) gate in a clinical setting. We quantify unauthorized information types admitted into the LLM's context, without assessing their disclosure in generated responses. We extend the CI gate with an externally enforced, subject-aware constraint that permits retrieval only when the information types about a document's subject are a subset of those authorized for the requester's role. We construct a document-content inventory using a 16-type information vocabulary, a rule-based extractor, and a subject-linkage classifier, evaluated against human annotations from the corpus used for rule development. On a synthetic clinic corpus of 105 documents and 24 requesters (2,520 requester-document flows), 81 of the 259 flows (31.3%) authorized by the baseline gate contain at least one information type prohibited for the recipient's role. In the 600 flows with human-annotated subject linkages, none of the 16 type-check denials is attributable to linkage errors. An ablation shows role-based and type-level enforcement are complementary: with the role check active, the type check denies those 81 flows, and with the type check active, the role check denies 100 others. However, joint enforcement renders 67 of the 105 documents inaccessible to every role their labels admit. Bundle-coverage analysis shows this restriction grows more likely as documents combine more information types, pointing to redaction or document decomposition. While the magnitudes are specific to this corpus and policy, the findings show a limit of document-level authorization in LLM-based retrieval systems.
