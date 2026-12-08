---
interest: medium
link: https://arxiv.org/abs/2612.06580
next_step: skim
priority: medium
slack_ts: '1796726425.105699'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: Generative Flows via Lifted Gaussian Transport
---
# Generative Flows via Lifted Gaussian Transport
> 原文: [https://arxiv.org/abs/2612.06580](https://arxiv.org/abs/2612.06580)

arXiv:2612.06580v1 Announce Type: new
Abstract: We propose Lifted Gaussian Transport (LGT), a flow-based generative model whose velocity field is available in closed form and requires only kernel evaluations and linear algebra. Given samples from a target distribution on $\mathbb R^d$, we lift both the target and a reference noise distribution to Gaussian measures on a reproducing kernel Hilbert space (RKHS), through their kernel mean and covariance embeddings. The closed-form Bures--Wasserstein geodesic between these measures induces an affine velocity field on the RKHS, which we bring back to $\mathbb R^d$ by forward matching, moving each particle in the direction whose feature-map image best approximates the prescribed feature displacement. We characterise the resulting projection error through a Riemannian analysis and introduce the lifting ratio, which quantifies the fraction of the prescribed displacement captured by the projection. By recomputing the lift after each step, our method induces a gradient flow of the squared Wasserstein distance between the lifted measures, with instantaneous decay rate is determined exactly by the average lifting ratio. The method requires no neural network training and admits an efficient, parallelised implementation on GPUs. Experiments on handwritten digits show that, through explicit regularisation, it achieves sample quality and diversity competitive with the neural baselines considered, at a fraction of their computational cost. More broadly, this approach opens a path towards a more tractable understanding of how regularisation governs generalisation in flow-based generative models.
