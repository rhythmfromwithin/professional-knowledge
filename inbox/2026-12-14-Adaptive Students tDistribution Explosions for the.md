---
interest: medium
link: https://arxiv.org/abs/2506.08484
next_step: skim
priority: low
slack_ts: '1797255485.140099'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: Adaptive Student's t-Distribution Explosions for the Fireworks Algorithm
---
# Adaptive Student's t-Distribution Explosions for the Fireworks Algorithm
> 原文: [https://arxiv.org/abs/2506.08484](https://arxiv.org/abs/2506.08484)

arXiv:2506.08484v2 Announce Type: replace
Abstract: Many real-world problems can be formulated as convex or non-convex optimization tasks. While convex optimization is well-established theoretically, solving non-convex problems remains challenging. As a swarm intelligence algorithm, the Fireworks Algorithm (FWA) has been widely studied and applied in practical domains, including fine-tuning large language models. However, existing FWA variants still have key limitations: as heuristic methods, their performance on convex problems falls short of state-of-the-art (SOTA) results, and most still rely on uniform sampling in their explosion operators, which is inefficient on complex problems. To address these limitations, this work proposes a Fireworks Algorithm based on Student's t-distribution (TFWA), grounded in an approximate Fisher-preconditioned natural-gradient perspective. TFWA leverages the tunable degrees of freedom of the t-distribution to adaptively balance exploration and exploitation. In low-dimensional settings, experiments on the CEC2013 and CEC2017 benchmark suites show that TFWA outperforms representative FWA variants and achieves performance comparable to competitive SOTA optimizers. For high-dimensional problems, we integrate Student's t-distribution sampling with an adaptive degrees-of-freedom mechanism into SF-FWA, yielding T-SF-FWA. Comparative experiments on the 1000-dimensional CEC'2013 LSGO suite show that this mechanism improves large-scale optimization performance. Additional sensitivity analysis, component ablation, Fisher-approximation verification, runtime benchmarking, and MuJoCo policy-search experiments further evaluate the robustness, efficiency, and application potential of the proposed mechanisms.
