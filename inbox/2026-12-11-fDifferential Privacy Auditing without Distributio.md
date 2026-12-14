---
interest: medium
link: https://arxiv.org/abs/2612.15603
next_step: skim
priority: high
slack_ts: '1797255467.210919'
source: cs.LG - Machine Learning
status: unread
title: $f$-Differential Privacy Auditing without Distributional Assumptions
---
# $f$-Differential Privacy Auditing without Distributional Assumptions
> 原文: [https://arxiv.org/abs/2612.15603](https://arxiv.org/abs/2612.15603)

arXiv:2612.15603v1 Announce Type: new
Abstract: Empirical auditing of differential privacy guarantees is commonly carried out by reducing a mechanism's output to a one-dimensional score and sweeping a threshold to infer whether a sample was used in training. Such a sweep is able to recover the full trade-off curve only if the score distributions have a monotone likelihood ratio. Notably, this is a property of the chosen score and not of the mechanism, and arbitrary post-processing does not generally preserve this property. Moreover, fitting a parametric trade-off curve to test points can produce invalid privacy lower bounds. Due to these reasons, most of the existing auditing methods may either lead to pessimistic lower bounds or give false lower bounds. We propose an auditing method that assumes neither monotonicity nor smoothness nor a parametric trade-off family, is able to accurately approximate the trade-off function and comes with high-confidence guarantees. On toy problems with non-monotone likelihood ratios and in black-box auditing of DP-SGD, it gives considerably tighter high-confidence bounds than threshold-based audits, whereas baselines without confidence guarantees can overstate the privacy loss.
