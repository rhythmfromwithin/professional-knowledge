---
interest: medium
link: https://arxiv.org/abs/2612.15629
next_step: skim
priority: medium
slack_ts: '1797166739.678949'
source: cs.RO - Robotics
status: unread
title: OOD-Aware Joint Prediction and Planning for Autonomous Driving with Contrastive
  Learning and Reconstruction-Based Filtering
---
# OOD-Aware Joint Prediction and Planning for Autonomous Driving with Contrastive Learning and Reconstruction-Based Filtering
> 原文: [https://arxiv.org/abs/2612.15629](https://arxiv.org/abs/2612.15629)

arXiv:2612.15629v1 Announce Type: new
Abstract: Data-driven approaches demonstrate significant potential in comprehending complex traffic scenarios and endowing driving with advanced intelligence. However, deploying agents trained exclusively on clean datasets, without sufficient exposure to critical or hazardous situations, poses significant safety risks. Collecting balanced, diverse, and safety-critical data remains prohibitively expensive in practice. Furthermore, learning-based models often struggle with out-of-distribution scenarios, leading to overconfident and unreliable predictions despite extensive training. To address these challenges, we propose a prediction and planning framework that uses Stackelberg-inspired sequential optimization and diffusion models to generate counterfactual samples. The encoder is trained on both positive and generated counterfactual samples, while the decoder is trained to reconstruct the anchors from the real dataset. During inference, joint prediction-and-planning candidates are filtered using their contrastive similarity scores and reconstruction errors, and a contingency plan is used when no candidate satisfies the filtering criteria. We trained our agent using the Argoverse 2 dataset and evaluated its performance across diverse datasets, including the Argoverse 2 test set, HighD, RounD, NGSIM, and NuScenes, under log replay, cooperative, hybrid cooperative, and adversarial environments in a closed-loop fashion. The best-performing variant achieves an overall successful-accomplishment rate of 85.3% in the aggregated evaluation results. A limitation of the current contingency mechanism is that it may respond conservatively to OOD cases and cause unnecessary stops.
