---
interest: medium
link: https://arxiv.org/abs/2612.25179
next_step: skim
priority: medium
slack_ts: '1797655697.630719'
source: cs.DC - Distributed Computing
status: unread
title: 'AlignDiag: Stage-Aware Multi-Source Diagnosis for Cross-Hardware Training
  Migration'
---
# AlignDiag: Stage-Aware Multi-Source Diagnosis for Cross-Hardware Training Migration
> 原文: [https://arxiv.org/abs/2612.25179](https://arxiv.org/abs/2612.25179)

arXiv:2612.25179v1 Announce Type: new
Abstract: Large language model training increasingly spans accelerator generations and vendors as model development outpaces datacenter renewal. Common frameworks make such migration practical, yet backend-specific implementations can introduce legitimate numerical differences under finite-precision arithmetic. Meanwhile, similar losses may conceal internal faults whose effects propagate through subsequent computations. Reliable diagnosis must distinguish permissible drift from material errors and separate their sources from downstream effects. We introduce AlignDiag, the first staged multi-source diagnostic framework for training migration. It builds a contract-grounded evidence library that distinguishes noise, permitted drift, and controlled faults while preserving their provenance and lineage. Building on this structured evidence, a semi-automated procedure selects role-aware rules without using evaluated metrics to define labels. With these rules fixed, AlignDiag automatically detects material divergence, localizes multiple error sources through iterative intervention, and uses targeted replay to verify their effects on downstream computations. Across our experiments, we organize 5,861 comparison pairs into 844 controlled groups covering expected variation and injected faults. Overall, AlignDiag achieves 98.61% accuracy distinguishing drift from faults. In prospective evaluations across GPU and NPU platforms, AlignDiag recovers injected source sets and validates endpoint recovery through joint interventions and individual withdrawals. When all sources are initially visible, multi-source localization reduces scans by 36.0% over a one-at-a-time strategy while preserving complete source recovery.
