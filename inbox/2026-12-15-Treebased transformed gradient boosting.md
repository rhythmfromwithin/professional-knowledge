---
interest: medium
link: https://arxiv.org/abs/2612.19355
next_step: skim
priority: medium
slack_ts: '1797485421.300309'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: Tree-based transformed gradient boosting
---
# Tree-based transformed gradient boosting
> 原文: [https://arxiv.org/abs/2612.19355](https://arxiv.org/abs/2612.19355)

arXiv:2612.19355v1 Announce Type: new
Abstract: Boosting algorithms such as gradient boosting machines (GBMs), NgBoost, and XGBoost are typically analyzed in isolation, despite all performing gradient descent. We introduce transformed gradient boosting (TGB), a framework that unifies them through their choice of descent direction, and which allows their convergence properties to be studied in a single setting. When using trees as base learners, we provide necessary and sufficient conditions for in-sample loss improvement and convergence, which in turn yield alternative proofs of these properties for GBMs and XGBoost. The same results show that NgBoost is not guaranteed to converge unless weighting is included when fitting the tree-based base learners. This is illustrated explicitly with a simple example and a simulation study. By introducing appropriate weights, we further show that the adjusted NgBoost method (WNGB) can be viewed as a version of XGBoost. That is, WNGB uses Hessians given by expected Fisher information matrices whereas XGBoost uses the corresponding observed Fisher information matrices.
Finally, since the loss functions often used in practice are given by the negative log-likelihoods of exponential dispersion family (EDF) models, we explicitly show how to estimate the parameters of this model using the TGB framework.
