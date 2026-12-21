---
interest: medium
link: https://arxiv.org/abs/2612.27665
next_step: skim
priority: low
slack_ts: '1797829394.919749'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: An ANN-like Temporal Spiking Neural Network for Direct Learning With Sparse
  Firing and Reduced Operator Complexity
---
# An ANN-like Temporal Spiking Neural Network for Direct Learning With Sparse Firing and Reduced Operator Complexity
> 原文: [https://arxiv.org/abs/2612.27665](https://arxiv.org/abs/2612.27665)

arXiv:2612.27665v1 Announce Type: new
Abstract: Artificial neural networks (ANNs) have achieved strong performance, but their dense multiply-and-accumulate operations, frequent memory access, and high-precision arithmetic limit efficiency on resource-constrained platforms. Spiking neural networks (SNNs) provide an event-driven alternative, and temporal coding can represent information with few spikes. However, direct training of multilayer temporal SNNs remains challenging because complex forward spike-time formulations can also complicate local derivative calculation in backpropagation. This paper proposes an ANN-like Temporal Spiking Neural Network (AT-SNN), a simplified temporal SNN model for direct learning with time-to-first-spike (TTFS) coding. Using a leaky integrate-and-fire (LIF) inspired membrane response, AT-SNN adopts a decay-crossing firing rule with a fixed threshold. In the transformed spike-time domain, this rule yields a denominator-free local response, enabling ANN-like weighted temporal propagation and simple local derivatives. Conditional firing converts each raw response into either a valid spike or a no-fire state, producing nonlinear temporal gating and input-dependent sparse activation. Compared with an ANN baseline under the same architecture, AT-SNN reduces active hidden neurons by 105.66 on average with only a 0.45 percentage-point test accuracy loss under a specific temporal input setting. Comparisons with representative fully connected temporal SNNs using TTFS coding on MNIST and Fashion-MNIST show competitive performance with a compact hidden-neuron budget. Formula-level operator analysis further indicates that AT-SNN requires fewer local arithmetic operations under the controlled dense-layer setting. Overall, AT-SNN provides a direct, sparse, and operator-efficient framework for temporal SNN learning.
