---
interest: medium
link: https://arxiv.org/abs/2612.39849
next_step: skim
priority: medium
slack_ts: '1798263035.675729'
source: cs.RO - Robotics
status: unread
title: Decision-Guided Adaptive Data Sampling for Autonomous Driving Model Training
---
# Decision-Guided Adaptive Data Sampling for Autonomous Driving Model Training
> 原文: [https://arxiv.org/abs/2612.39849](https://arxiv.org/abs/2612.39849)

arXiv:2612.39849v1 Announce Type: new
Abstract: Large-scale driving datasets are widely used to expose autonomous driving models to diverse scenes. However, real-world datasets often contains redundant scenes, creating biased distributions in which safety-critical scenarios are highly rare. This limits models' exposure to safety-relevant scenarios and degrades their performance on safety-critical scenarios. Moreover, the optimal balance between the long tail and common driving scenes cannot be determined in advance because it depends on the definition of rarity, training stability, and model characteristics. To address this problem, we propose a training framework that dynamically optimizes model experience through ontology-based data sampling. The ontology represents driving decisions and their causal factors, allowing scenes to be evaluated not only by model performance but also by driving-relevant events. Using this representation, the framework updates the training dataset according to the learning status of the models. Our experiments show that our method improves the data-efficiency of training and performance in rare driving scenarios.
