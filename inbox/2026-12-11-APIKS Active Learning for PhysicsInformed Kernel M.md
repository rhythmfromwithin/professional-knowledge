---
interest: medium
link: https://arxiv.org/abs/2612.15598
next_step: skim
priority: medium
slack_ts: '1797166734.930879'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: 'A-PIKS: Active Learning for Physics-Informed Kernel Methods'
---
# A-PIKS: Active Learning for Physics-Informed Kernel Methods
> 原文: [https://arxiv.org/abs/2612.15598](https://arxiv.org/abs/2612.15598)

arXiv:2612.15598v1 Announce Type: new
Abstract: We study active learning of an unknown function that satisfies a known linear differential equation. How can the equation guide where to observe function values? Can the equation reduce the number of value observations needed for a given prediction accuracy, and by how much? We consider physics-informed kernel methods (PIKS), which combine value observations with observations of a linear differential operator applied to the function. We propose A-PIKS, a two-phase greedy algorithm that selects points with the highest uncertainty. The first phase collects differential observations until differential uncertainty falls below a prescribed threshold. The second selects value observations using the differential data until value uncertainty falls below a prescribed threshold. In the noiseless setting, we prove finite termination. Under a reconstruction assumption, we derive bounds that quantify how both observation budgets reduce prediction uncertainty throughout the domain. For a fixed number of value observations, the bound eventually saturates as the number of differential observations increases. Explicit rates for periodic Sobolev kernels and numerical experiments illustrate these results. An incremental implementation reduces the computational cost of greedy sampling.
