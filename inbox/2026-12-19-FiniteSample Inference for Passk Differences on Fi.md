---
interest: medium
link: https://arxiv.org/abs/2612.28138
next_step: skim
priority: medium
slack_ts: '1797829397.156809'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: Finite-Sample Inference for Pass@k Differences on Fixed Language Model Benchmarks
---
# Finite-Sample Inference for Pass@k Differences on Fixed Language Model Benchmarks
> 原文: [https://arxiv.org/abs/2612.28138](https://arxiv.org/abs/2612.28138)

arXiv:2612.28138v1 Announce Type: new
Abstract: We compare two language models on a fixed set of questions. Each model makes $R$ independent attempts per question. For every $1\le k\le R$, we give a finite-sample confidence interval for the difference in average probabilities of solving a question in $k$ attempts. Fractional weights let us use every subset of attempts without rounding $R/k$ down. The variance of a binary $k$-attempt score admits an unbiased estimate exactly when $2k\le R$. For larger $k$, we bound the effect of overlap by counting questions solved exactly once. The resulting intervals use only success counts under independent model runs. For paired draws, one additional count per question recovers the interval based on the full pairs. We give separate bounds for lost pairings and for arbitrary dependence between runs. On 1,060 public mathematics questions with 128 attempts per model, simultaneous 95% lower bounds are positive at budgets 1 through 10 under independent runs and 1 through 8 under arbitrary cross-model dependence. Neither band establishes a loss at larger budgets.
