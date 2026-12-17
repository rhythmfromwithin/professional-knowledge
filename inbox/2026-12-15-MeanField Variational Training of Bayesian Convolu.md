---
interest: medium
link: https://arxiv.org/abs/2612.19337
next_step: skim
priority: medium
slack_ts: '1797485418.458829'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: Mean-Field Variational Training of Bayesian Convolutional Neural Networks
---
# Mean-Field Variational Training of Bayesian Convolutional Neural Networks
> 原文: [https://arxiv.org/abs/2612.19337](https://arxiv.org/abs/2612.19337)

arXiv:2612.19337v1 Announce Type: new
Abstract: Variational inference is widely used to approximate intractable posterior distributions in Bayesian neural networks. However, the Monte Carlo estimation of gradients of the variational objective can make training computationally expensive. Motivated by recent developments in the mean-field analysis of Bayesian neural networks, we adapt the Minimal-VI training scheme introduced in \cite{Descours2023LawOL} to convolutional architectures. The underlying idea is to retain the leading-order contributions of the expected-loss gradient in the large-width regime, thereby reducing the computational cost of variational training. In particular, we consider a shallow Bayesian convolutional neural network for monocular depth estimation and compare standard Monte Carlo variational training with Minimal-VI. Numerical experiments on the NYU Depth v2 dataset show that Minimal-VI substantially reduces training time at the expense of a moderate increase in prediction error. Furthermore, we investigate how empirical measures of the variational parameters behave as network width increases, providing numerical evidence consistent with a common mean-field limit for the two training schemes. These findings highlight the potential of mean-field theory for designing computationally efficient variational training algorithms and motivate further theoretical investigation.
