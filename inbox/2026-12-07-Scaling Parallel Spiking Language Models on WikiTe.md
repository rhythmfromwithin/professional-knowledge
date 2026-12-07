---
interest: medium
link: https://arxiv.org/abs/2612.06446
next_step: skim
priority: low
slack_ts: '1796629119.940249'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: 'Scaling Parallel Spiking Language Models on WikiText-2: Benchmarking StateLeaky
  and Two Higher-Order Extensions'
---
# Scaling Parallel Spiking Language Models on WikiText-2: Benchmarking StateLeaky and Two Higher-Order Extensions
> 原文: [https://arxiv.org/abs/2612.06446](https://arxiv.org/abs/2612.06446)

arXiv:2612.06446v1 Announce Type: cross
Abstract: Spiking neural networks (SNNs) promise sparse, event-driven computation, but training them on language has been limited by sequential backpropagation through time. StateLeaky, a reset-free leaky integrate-and-fire layer that trains as a parallel convolution, removes this bottleneck. We benchmark it on WikiText-2 against parameter-matched Transformer and GRU baselines, and we add two parallelizable extensions: ComplexStateLeaky, which uses oscillatory complex eigenvalues, and SecondOrderStateLeaky, which cascades two leaky filters and reads out both states. A grid of 109 runs covers three model sizes (1.9M to 17.5M parameters), five context lengths (128 to 2048), and two ablations under an identical 40M-token budget. At the small scale, StateLeaky trails the GRU by 49 test perplexity points and the Transformer by about 2 points at context 512, but it degrades by 7% from context 128 to 2048 while the Transformer degrades by 50%. Neither extension improved on StateLeaky. The dual-state readout was the best second-order design, and zero-frequency initialization restored StateLeaky-level quality for the complex model. Estimated energy per token is 13% to 18% below the Transformer, mostly because the sequence mixer is cheaper, not because of spike sparsity. Models were still improving when the budget ended, so all findings are fixed-budget comparisons rather than converged results.
