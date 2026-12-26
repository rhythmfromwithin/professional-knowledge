---
interest: medium
link: https://arxiv.org/abs/2612.39832
next_step: skim
priority: high
slack_ts: '1798263033.090599'
source: cs.LG - Machine Learning
status: unread
title: A Randomized Sketching Framework for Weak-Form PDE Identification from Streaming
  Data
---
# A Randomized Sketching Framework for Weak-Form PDE Identification from Streaming Data
> 原文: [https://arxiv.org/abs/2612.39832](https://arxiv.org/abs/2612.39832)

arXiv:2612.39832v1 Announce Type: new
Abstract: Offline weak-form sparse identification of nonlinear dynamics (WSINDy) processes the full dataset in batch. We develop a streaming WSINDy formulation to identify partial differential equations (PDEs) from high-resolution data under memory constraints. Separable space-time test functions enable streaming assembly of the overdetermined linear system by separating spatial integration of incoming snapshots from deferred temporal integration. A snapshot records the field over the spatial grid at one sampling time. Each snapshot yields a block of $K\_x$ rows, one per spatial query point. The block contains a target vector for the selected state component and a library matrix with one column per candidate PDE term. We use randomized sketching to reduce storage. A single fixed Gaussian sketch, shared by all snapshots, reduces each block from $K\_x$ to $k$ rows. It combines only rows from the same sampling time. We integrate the retained blocks over the full observation interval. Sparse regression estimates PDE coefficients without reconstructing the original snapshots. For fixed $k$, storage per sketched block is independent of spatial resolution. The empirically selected $k$ is the only additional tuning parameter. We derive a sufficient condition on $k$ under which the relative difference between the solutions to the sketched and unsketched full-library least squares sub-problems associated with the sparse regression is bounded with high probability. Empirical tests on four benchmark PDEs show accuracy comparable to offline WSINDy with reduced memory requirements. The method provides more reliable recovery of the correct terms than an online variant of WSINDy under comparable, limited memory budgets.
