---
interest: medium
link: https://arxiv.org/abs/2612.06739
next_step: skim
priority: low
slack_ts: '1796726429.221899'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: Stochastic threshold sampling of exponential family activations and their gradients
  for efficient in-memory computing and learning
---
# Stochastic threshold sampling of exponential family activations and their gradients for efficient in-memory computing and learning
> 原文: [https://arxiv.org/abs/2612.06739](https://arxiv.org/abs/2612.06739)

arXiv:2612.06739v1 Announce Type: new
Abstract: We present a stochastic computing framework to efficiently implement nonlinear neuron activations in mixed-signal hardware using a sampled bipolar state drawn by comparing neuron preactivations to a noisy threshold. In expectation, the nonlinearity in the activation realized by this state converges to the cumulative density function (CDF) of the underlying noise distribution. Leveraging the cumulant identity of exponential family distributions, we show that computing the XOR between successive samples of these bipolar states in expectation yields the exact derivative of the activation, as the product of the cumulative probability and its complement. These samples can thus be combined for inference in the forward direction, and gradient estimation in the back-propagating direction. We demonstrate this Samples-All-the-WaY (SAWY) framework on multi-layer networks with dense linear weights, as can be implemented by analog crossbar arrays, and various effective nonlinearities including (clipped) ReLU, sigmoids and softmax-variants, all implemented by appropriately shaping the input-referred noise distribution of a simple comparator. Together, these advances facilitate robust low-complexity realization of in-memory computing systems for general AI at the edge by reducing all inter-layer processing and communication to reconfigurable binary operations that act on noisy samples of analog threshold variables. Exploiting intrinsic thermal noise as a source of entropy could thus offer a path towards a mixed-signal realization of thermodynamic computing that approaches fundamental limits of noise-energy efficiency.
