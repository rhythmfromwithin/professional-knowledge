---
interest: medium
link: https://arxiv.org/abs/2612.17944
next_step: skim
priority: medium
slack_ts: '1797420918.013539'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: When Does Row Normalization Help Spectral Gradient Descent? A Statistical Perspective
---
# When Does Row Normalization Help Spectral Gradient Descent? A Statistical Perspective
> 原文: [https://arxiv.org/abs/2612.17944](https://arxiv.org/abs/2612.17944)

arXiv:2612.17944v1 Announce Type: new
Abstract: Spectral gradient descent (SpecGD), an idealized version of the Muon optimizer, promotes spectrally balanced updates. However, their row norms can remain highly unequal, allowing a few neurons to dominate the update. This has motivated the addition of row normalization after polar decomposition, whose statistical consequences remain poorly understood. We investigate the effect of row normalization on SpecGD in a binary classification model with matrix-valued inputs, anisotropic noise, and corrupted labels. Comparing gradient descent and spectral gradient descent, with and without row normalization, we characterize the implicit biases of all four algorithms and derive effective signal-to-noise ratios that yield sufficient conditions for benign and catastrophic overfitting. Our results show that spectral normalization can improve generalization when the signal aligns with low-variance columns, whereas row normalization can be beneficial when the signal aligns with low-variance rows. Their combination can exploit both effects, but either normalization may also degrade generalization when the signal aligns with high-variance directions.
