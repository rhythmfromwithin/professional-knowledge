---
interest: medium
link: https://arxiv.org/abs/2612.11935
next_step: skim
priority: medium
slack_ts: '1797000093.305089'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: "Certified Bounds for KL-Constrained Robust Optimal Transport via $\epsilon$-Contamination\
  \ Sets"
---
# Certified Bounds for KL-Constrained Robust Optimal Transport via $\epsilon$-Contamination Sets
> 原文: [https://arxiv.org/abs/2612.11935](https://arxiv.org/abs/2612.11935)

arXiv:2612.11935v1 Announce Type: new
Abstract: Optimal transport (OT) compares probability distributions while accounting for their underlying geometry. However, it enforces fixed marginals, making it sensitive to their uncertainty. Robust OT (ROT) accounts for such uncertainty by allowing marginals to vary within ambiguity sets, but the constrained problem can be computationally demanding for generic convex solvers. Penalty-based relaxations, such as unbalanced OT, are more tractable but control marginal deviations only indirectly, possibly violating prescribed constraints. For finite categorical marginals under independent sampling and uniform misclassification over the remaining categories, we obtain both explicit control over marginal deviations and tractable computation. Using sample sizes, a noise-rate upper bound and known positive lower bounds on clean category probabilities, we calibrate Kullback--Leibler (KL) ball radii for both marginals with finite-sample coverage guarantees. Inner and outer approximations of these balls by Linear Vacuous (LV) distortion balls have a structure that reduces the surrogate problems to standard balanced OT, solvable with existing solvers. The outer and inner optima thus yield certified lower and upper bounds, respectively, on the exact KL-constrained ROT value. We empirically assess bound tightness on synthetic data and demonstrate reduced runtime on controlled CIFAR-10 and CIFAR-10N screening tasks while preserving all tested decisions of direct constrained optimization.
