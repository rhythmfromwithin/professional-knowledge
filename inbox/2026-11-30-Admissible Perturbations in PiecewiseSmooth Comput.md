---
interest: medium
link: https://arxiv.org/abs/2611.35034
next_step: skim
priority: low
slack_ts: '1796139400.043379'
source: cs.CR - Cryptography and Security
status: unread
title: Admissible Perturbations in Piecewise-Smooth Computation
---
# Admissible Perturbations in Piecewise-Smooth Computation
> 原文: [https://arxiv.org/abs/2611.35034](https://arxiv.org/abs/2611.35034)

arXiv:2611.35034v1 Announce Type: new
Abstract: A parameter update can change a discrete routing decision and invalidate an output bound derived on the original branch. For a finite acyclic graph with comparison-based gates, we give a sufficient condition for a fixed-branch bound to survive native finite-precision routing. We characterize the smallest set of gates that restores a parent trace, when a new write direction strictly increases first-order gain, and which writes preserve protected hidden states after the final router. We test these results on a 30.5-billion-parameter mixture of experts using a function-completion workload. On a protected prefix, a reciprocal expert exchange reproduced and removed a KL violation of $3.24\times10^{-4}$ while the predicted token stayed the same. On another prefix, one exchange accounted for twelve downstream changes in expert membership. At fixed parent, batch and radius, two margin constraints from the failing prefixes yielded an update that lowered sensitive-token training loss by $4.52\times10^{-4}$ and passed all 10,000 protected positions. At a later matched step, a sixth output axis raised the maximum first-order gain by 69.8% under the same 26 gate constraints. After the final router, ten consecutive updates passed the 10,000-position guard through batch 50 as mean loss on 1,099 fixed sensitive training positions fell from 1.062938 to 1.059590. After 40 training batches, the open-loop checkpoint exceeded the KL cap at 6,734 of 10,000 protected positions and lost 38 of 155 previously passing tests, while the guarded checkpoint passed the full scan and retained all 155.
