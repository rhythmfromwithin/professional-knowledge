---
interest: medium
link: https://arxiv.org/abs/2612.08151
next_step: skim
priority: low
slack_ts: '1796911582.759309'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: 'Spike-FL: Open-Source Federated Learning Framework for Spiking Neural Networks'
---
# Spike-FL: Open-Source Federated Learning Framework for Spiking Neural Networks
> 原文: [https://arxiv.org/abs/2612.08151](https://arxiv.org/abs/2612.08151)

arXiv:2612.08151v1 Announce Type: new
Abstract: We introduce Spike-FL, a Federated Learning (FL) framework for Spiking Neural Networks (SNNs), the fundamental computational model underlying neuromorphic computing. Spike-FL enables multiple entities performing a neuromorphic task to collaboratively train a shared model without exchanging their local data. By leveraging data distributed across entities, FL effectively exploits a larger and more diverse dataset, potentially improving model generalization while preserving local data privacy. Spike-FL supports the major FL architectures, including centralized, hierarchical, asynchronous, heterogeneous, and vertical FL, as well as all feasible combinations thereof. It accommodates both Independent and Identically Distributed (IID) and non-IID data distributions, enabling the evaluation of FL under diverse data-partitioning scenarios. It integrates three widely used SNN frameworks, namely snnTorch, Lava/SLAYER, and Brian 2, and supports the three main SNN training approaches, namely surrogate-gradient backpropagation, Artificial Neural Network (ANN)-to-SNN conversion, and Spike-Timing-Dependent Plasticity (STDP). This broad range of configurations provides a comprehensive entry point for exploring SNN-based FL within a single framework. Users can configure and launch an FL experiment through a single command-line instruction, using a set of flags to specify the FL architecture and associated parameters. Spike-FL is released as open-source software and is available at https://github.com/iKaskampas/Spike-FL. The repository also includes several SNN models trained on neuromorphic datasets, achieving competitive accuracy and providing reference baselines for evaluating the performance of FL experiments.
