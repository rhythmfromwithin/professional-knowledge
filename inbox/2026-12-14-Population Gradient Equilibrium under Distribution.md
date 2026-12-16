---
interest: medium
link: https://arxiv.org/abs/2612.17612
next_step: skim
priority: medium
slack_ts: '1797420915.896199'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: Population Gradient Equilibrium under Distribution Drift
---
# Population Gradient Equilibrium under Distribution Drift
> 原文: [https://arxiv.org/abs/2612.17612](https://arxiv.org/abs/2612.17612)

arXiv:2612.17612v1 Announce Type: new
Abstract: Gradient equilibrium means that the average loss gradient along an online sequence converges to zero, yielding interpretable guarantees on bias and calibration. However, balance over past observations need not translate into accurate predictions at the next time step. Distribution drift can leave a predictor systematically biased or miscalibrated when it is deployed. We study two routes to deployment-time population gradient equilibrium. One route draws an iterate from a trajectory of constant-step online gradient descent (GD), a procedure we call GD checkpoint sampling. The other, rolling batch optimization, fits a model on a recent window of observations. We evaluate both methods on the next observation, which may depend on the training history. For checkpoint sampling, an exact finite-time identity separates the expected deployment gradient into an endpoint term, measuring net movement of the online iterates, and a mismatch term, comparing the fields driving the updates with the deployment time field. We propose weak and strong population restorative conditions that control the endpoint contribution and give sufficient conditions for strong restorativity under logistic, quantile, and squared losses. The rolling batch identity separates the empirical residual, an estimation term, and field mismatch. We bound the estimation term under temporal dependence and derive exact mismatch formulas for both deployment rules under all three losses. For canonical generalized linear models, averaging checkpoint means preserves the residual moments without checkpoint randomization and does not increase loss when the loss is convex in the predicted mean. Experiments on conformal prediction and group debiasing characterize the memory--adaptation tradeoff, show that gradient balance and prediction risk can favor different choices, and illustrate loss reduction through mean averaging.
