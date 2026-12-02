---
interest: medium
link: https://arxiv.org/abs/2611.38469
next_step: skim
priority: medium
slack_ts: '1796245934.108349'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: Model Order Selection for Overparameterized Hidden Markov Models
---
# Model Order Selection for Overparameterized Hidden Markov Models
> 原文: [https://arxiv.org/abs/2611.38469](https://arxiv.org/abs/2611.38469)

arXiv:2611.38469v1 Announce Type: new
Abstract: In an overparameterized HMM, additional fitted states may be weakly occupied, behaviorally redundant, or unstable rather than representing new dynamics. Therefore, selecting the optimal number of hidden states requires distinguishing nominal states from genuinely distinct latent structure. We propose a novel method called the Behavioral-Complexity Model-Order Selection (BCMOS). It combines posterior state occupancy with a similarity measure that incorporates both emission and transition behaviors. The method yields an effective behavioral state count \(K\_{\mathrm{BEH}}\) that is evaluated across candidate orders $K$ to form an effective-complexity curve and converted into a nominal model-order estimate using segmented regression and stability of the estimated breakpoint across a grid of behavioral weights. The diagnostic experiments and theoretical analysis identify scalar compression as an important limitation of the current procedure. Applying this methodology to the MSFT limit order book dataset, BCMOS selects a parsimonious interior order \(K=15\), while BIC attains its minimum at the upper candidate boundary \(K=30\). Overall, behavioral complexity provides a complementary perspective on HMM order selection by focusing on the emergence of distinct latent structure rather than likelihood improvement alone.
