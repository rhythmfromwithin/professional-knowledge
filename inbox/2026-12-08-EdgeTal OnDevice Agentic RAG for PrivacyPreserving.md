---
interest: medium
link: https://arxiv.org/abs/2612.08013
next_step: skim
priority: high
slack_ts: '1796813610.041279'
source: cs.AI - Artificial Intelligence
status: unread
title: 'EdgeTal: On-Device Agentic RAG for Privacy-Preserving Talent Discovery'
---
# EdgeTal: On-Device Agentic RAG for Privacy-Preserving Talent Discovery
> 原文: [https://arxiv.org/abs/2612.08013](https://arxiv.org/abs/2612.08013)

arXiv:2612.08013v1 Announce Type: new
Abstract: Recruitment professionals increasingly rely on cloud-based LLMs to screen candidate resumes, but transmitting resumes containing Personally Identifiable Information to third-party servers introduces significant data protection risks under GDPR and CCPA. Current mobile recruitment tools remain limited to keyword search, lacking the semantic reasoning needed to match candidates by conceptual fit. This study evaluates the feasibility of agentic semantic retrieval and generative candidate analysis entirely on a mobile device, eliminating cloud processing while maintaining practical utility. EdgeTal, a native Android application, implements an on-device agentic Retrieval-Augmented Generation (RAG) pipeline with three stages: query embedding via Google MediaPipe, vector-based retrieval using ObjectBox with cosine similarity, and generative profile analysis using a quantised Gemma-2B model (Int4). The system was evaluated using the Kaggle Resume Dataset (2,484 entries; N = 1,500 subset) across fifteen semantic queries at three abstraction tiers, across two device tiers: a Xiaomi Redmi Note 7 (4 GB RAM, Snapdragon 660) and a Google Pixel 7 Pro (12 GB RAM, Tensor G2). Keyword search achieved zero Precision@10 on abstract and complex conceptual queries, while semantic search achieved a mean Precision@10 of 0.48 on the same queries. Semantic retrieval completed in under 300 milliseconds on both devices, and human evaluators (four-dimension Likert scale, inter-rater reliability assessed) rated generated analysis reports 4.00/5 on accuracy (Cohen kappa = 0.833). On-device agentic RAG presents a viable, privacy-compliant alternative to cloud-based recruitment AI, achieving practical retrieval speeds and useful generative analysis on commodity mobile hardware.
