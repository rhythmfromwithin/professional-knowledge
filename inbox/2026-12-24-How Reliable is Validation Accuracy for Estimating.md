---
interest: medium
link: https://arxiv.org/abs/2612.38132
next_step: skim
priority: low
slack_ts: '1798176866.054759'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: How Reliable is Validation Accuracy for Estimating Surrogate Model Generalization
  in Surrogate-Assisted Evolutionary Algorithms?
---
# How Reliable is Validation Accuracy for Estimating Surrogate Model Generalization in Surrogate-Assisted Evolutionary Algorithms?
> 原文: [https://arxiv.org/abs/2612.38132](https://arxiv.org/abs/2612.38132)

arXiv:2612.38132v1 Announce Type: new
Abstract: Surrogate-assisted evolutionary algorithms (SAEAs) address expensive optimization problems using surrogate models to approximate computationally expensive evaluation functions. To develop effective SAEAs, evaluating the generalization performance of surrogate models during the search process is crucial. In practice, surrogate accuracy is typically estimated using validation accuracy computed from a holdout subset of the limited training data. This estimate is then used to guide parameter tuning or surrogate model selection. However, whether validation accuracy reliably reflects test accuracy on unseen data is unclear, especially when only a small training dataset is available in SAEAs. Despite its practical importance, the relationship between validation and test accuracies in SAEAs has not been systematically investigated. This study examines the reliability of validation accuracy as an indicator of surrogate model generalization. Toward this goal, we implement surrogate-assisted particle swarm optimization with a generation-based strategy and employ a radial basis function (RBF) model as a surrogate, which is commonly used in recent SAEA research. Experiments are conducted on CEC 2015 benchmark problems to analyze the relationship between validation and test accuracies. The results reveal that validation accuracy does not consistently correlate with test accuracy, suggesting that it is not a reliable indicator of surrogate model generalization in SAEAs.
