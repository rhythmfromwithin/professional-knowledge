---
interest: medium
link: https://arxiv.org/abs/2612.27791
next_step: skim
priority: medium
slack_ts: '1797829400.532229'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: Natural Gradient Bayesian Filtering with Mixture of Gaussian Representation
---
# Natural Gradient Bayesian Filtering with Mixture of Gaussian Representation
> 原文: [https://arxiv.org/abs/2612.27791](https://arxiv.org/abs/2612.27791)

arXiv:2612.27791v1 Announce Type: new
Abstract: In nonlinear Bayesian filtering, a finite mixture of Gaussians (MOG) can represent complex multimodal posteriors while retaining tractable Gaussian computations within each component. The natural gradient Gaussian approximation (NANO) filter offers an effective approach to nonlinear state estimation by directly optimizing the posterior mean and covariance over the single-Gaussian family. Extending this optimization framework to MOGs, however, poses two fundamental challenges. In prediction, the logarithm of the mixture density couples the components, precluding a closed-form solution to the mixture projection. In the measurement update, redistributing weight between coincident components leaves the marginal density unchanged, rendering the Fisher information matrix singular and the natural gradient ill-defined. To address these challenges, we propose NANO-M, a natural gradient Bayesian filter with a Gaussian mixture representation. For prediction, we derive a separable surrogate that decouples the intractable mixture projection into independent Gaussian projections and a weight optimization problem. We show that its optimizer preserves the weights and performs componentwise moment matching, and establish an explicit bound on the approximation gap. For the measurement update, we introduce the component label into the Fisher geometry to distinguish components even when their densities coincide. We prove that the resulting joint Fisher information matrix is positive definite and block diagonal in the interior of the parameter space, yielding closed-form natural gradient recursions for all mixture parameters.
