---
interest: medium
link: https://arxiv.org/abs/2612.25706
next_step: skim
priority: medium
slack_ts: '1797741473.350569'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: Robust Transfer Learning in Likelihood Agnostic Bayesian Regression Models
---
# Robust Transfer Learning in Likelihood Agnostic Bayesian Regression Models
> 原文: [https://arxiv.org/abs/2612.25706](https://arxiv.org/abs/2612.25706)

arXiv:2612.25706v1 Announce Type: new
Abstract: Transfer learning (TL) is a popular technique for leveraging information from auxiliary source studies to improve inference in a target population. However, gains in estimation accuracy do not necessarily translate to improved uncertainty quantification. Moreover, existing high-dimensional TL regression methods typically require separate computational procedures for different outcome models. We propose Spike-and-Slab Transfer Learning (SSTL), a likelihood-agnostic Bayesian TL framework for high-dimensional regression. Using a latent Gaussian representation, we construct flexible discrete spike-and-slab priors and develop a general-purpose Monte Carlo algorithm for posterior inference that converges exponentially fast for a broad range of outcome distributions. Theoretically, we show that under potentially censored outcomes, SSTL achieves faster contraction rates and detects smaller signals than single-study methods when there is at least one informative source study. Furthermore, we establish a Bernstein-von Mises theorem for SSTL that quantifies first-order rate efficiency gains for uncertainty quantification. SSTL consistently outperforms existing approaches across two cancer application studies and multiple simulations covering linear, generalized linear, survival, quantile, and robust regression. An R package implementing SSTL is available at https://github.com/andyljk/SSTL.
