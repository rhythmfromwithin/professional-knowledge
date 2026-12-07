---
interest: medium
link: https://arxiv.org/abs/2612.06810
next_step: skim
priority: medium
slack_ts: '1796629120.865929'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: 'The One-Step Symmetry Defect of Stochastic Gradient Descent: Where Noise-Only
  Diffusion Misleads'
---
# The One-Step Symmetry Defect of Stochastic Gradient Descent: Where Noise-Only Diffusion Misleads
> 原文: [https://arxiv.org/abs/2612.06810](https://arxiv.org/abs/2612.06810)

arXiv:2612.06810v1 Announce Type: new
Abstract: Continuous-time and diffusion approximations underpin current accounts of how stochastic gradient descent (SGD) interacts with continuous parameter symmetries and motivate training-time interventions. We derive an exact per-mini-batch description in terms of the one-step symmetry defect, which measures the failure of the SGD update map to commute with the symmetry flow. Its leading expansion unifies the noise-balance and squared-gradient terms. For the rescaling channels considered here, each sample gradient is orthogonal to the symmetry direction. The exact normalized drift agrees with the second-order continuum prediction through $O(\eta^2)$, and a one-step test resolves the $O(\eta^3)$ discreteness correction. Near a symmetry-channel balance point on Fashion-MNIST, the two terms nearly cancel. The noise-only prediction then gives a statistically resolved drift. The observed net drift remains consistent with zero, while the paired per-seed gap between the two is resolved. The associated noise-only controller amplifies orbit wandering. Feedback on the observed normalized drift suppresses it, and a full-dataset noise-only oracle reproduces the amplification. The exact finite-step prediction and drift-feedback controller transfer to a CIFAR-10 convolutional network. The same defect yields a proved multi-time Markov hierarchy, with lagged responses predicted within error and the unbroken-symmetry reference rejected at up to $16$ standard errors. It also yields a formal diffusion-level broken Ward--Takahashi identity whose response current is measured by perturbing the update. The experiments use small networks under plain SGD and show that finite-step symmetry breaking controls drift prediction and intervention near balance.
