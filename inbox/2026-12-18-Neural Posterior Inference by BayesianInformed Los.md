---
interest: medium
link: https://arxiv.org/abs/2612.25367
next_step: skim
priority: high
slack_ts: '1797741472.340519'
source: cs.LG - Machine Learning
status: unread
title: Neural Posterior Inference by Bayesian-Informed Losses
---
# Neural Posterior Inference by Bayesian-Informed Losses
> 原文: [https://arxiv.org/abs/2612.25367](https://arxiv.org/abs/2612.25367)

arXiv:2612.25367v1 Announce Type: new
Abstract: Bayesian inverse problems provide principled image reconstruction together with posterior uncertainty estimates, but accurate inference often requires computationally expensive iterative solvers. We introduce a deterministic deeplearning framework that uses Bayesian-Informed losses during training and does not require precomputed reconstruction targets (ground truth). In the linear-Gaussian setting, our models learn both the Wiener posterior mean and posterior covariance vector actions. We further extend this principle beyond linear-Gaussian inference to MAP estimation for generic nonlinear inverse problems. Experiments on masking, convolutional responses, and lognormal signals show close agreement with conventional state-of-the-art reference solutions, achieving reconstruction peak signal-to-noise ratios (PSNRs) of approximately 60 dB, strong Fourier-domain agreement, and over 95% agreement for covariance-vector products. At 1024 x 1024 resolution, the learned inference operators provide speedups of up to 1000 compared with iterative reference inference. These results demonstrate that objective-driven neural networks can provide fast approximations of both Bayesian reconstruction and uncertainty while retaining the structure of the underlying inference problem.
