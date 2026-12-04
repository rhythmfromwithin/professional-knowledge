---
interest: medium
link: https://arxiv.org/abs/2611.38217
next_step: skim
priority: medium
slack_ts: '1796345269.552809'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: Online Conformal Prediction Methods for Sequential Loss Minimization
---
# Online Conformal Prediction Methods for Sequential Loss Minimization
> 原文: [https://arxiv.org/abs/2611.38217](https://arxiv.org/abs/2611.38217)

arXiv:2611.38217v1 Announce Type: new
Abstract: In many online or sequential decision-making problems, the goal is to minimize a sum of loss functions by taking actions sequentially based on newly revealed features. We consider such a setting, where the loss depends on a class label that is revealed after the action, and where a probabilistic classifier is available. A natural approach is to consider a best response action that calculates the expected loss of each action and then chooses the optimal one. However, when the predictor is miscalibrated, this approach can lead to costly actions. Motivated by advances in conformal prediction, we instead consider a different approach, which is less sensitive to the accuracy of the probabilistic predictions. We propose Decision-Aware Online Conformal Prediction (DCP), a method to construct a sequence of prediction sets for the outcomes, and then choose actions robustly based on these sets. While there are many existing methods for online conformal prediction, these do not take the downstream actions and losses into consideration. We show that our methods satisfy long-term empirical coverage and certain bounded regret guarantees. On four time series problems, where even powerful probabilistic classifiers can sometimes be inaccurate, DCP compares favorably in terms of decision loss to several baselines.
