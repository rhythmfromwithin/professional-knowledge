---
interest: medium
link: https://arxiv.org/abs/2611.38823
next_step: skim
priority: low
slack_ts: '1796345271.137669'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: 'SPARC: Task-Free Class-Incremental Learning for Deep Spiking Neural Networks
  under a Local Rule'
---
# SPARC: Task-Free Class-Incremental Learning for Deep Spiking Neural Networks under a Local Rule
> 原文: [https://arxiv.org/abs/2611.38823](https://arxiv.org/abs/2611.38823)

arXiv:2611.38823v1 Announce Type: new
Abstract: On-device continual learning in deep SNNs must address catastrophic forgetting while relying on neuromorphic-compatible local learning rules. We present SPARC, a task-free class-incremental framework that combines one-bit latent replay with TESS local learning algorithm. SPARC aligns per-task partitions of trainable channels and TESS's fixed feedback/readout matrix, protecting prior knowledge while retaining a single global classifier over all observed classes. Layer-local readouts further reduce adaptation to one trainable convolutional layer, allowing the remaining pretrained tail to be discarded. Across four benchmarks with a frozen out-of-distribution VGG-9 backbone, SPARC's peak training memory is constant in the number of timesteps, where BPTT's grows linearly with them, and each update costs 12x fewer synaptic operations than BPTT. The saving against BPTT-based methods is already significant on static images (2.3x at T=6) and decisive on the long event sequences that motivate event-based sensing (15.5x at T=60). Despite that lower cost, SPARC achieves 1.8-3.3 pp higher accuracy than plain Latent Replay (LR), showing the gain is not merely a memory-saving trade-off.
