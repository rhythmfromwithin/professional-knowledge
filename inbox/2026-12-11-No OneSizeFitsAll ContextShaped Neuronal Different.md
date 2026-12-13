---
interest: medium
link: https://arxiv.org/abs/2612.16361
next_step: skim
priority: low
slack_ts: '1797166739.551829'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: 'No One-Size-Fits-All: Context-Shaped Neuronal Differentiation for Fully Spike-Driven
  LLM Conversion'
---
# No One-Size-Fits-All: Context-Shaped Neuronal Differentiation for Fully Spike-Driven LLM Conversion
> 原文: [https://arxiv.org/abs/2612.16361](https://arxiv.org/abs/2612.16361)

arXiv:2612.16361v1 Announce Type: new
Abstract: Converting pretrained large language models (LLMs) into spiking neural networks (SNNs) offers a path toward event-driven inference. Existing fully spike-driven conversion methods, however, typically share an interval partition and temporal code across instances of a nonlinear primitive. We call this a phenotype-context mismatch when instances across layers and module sites differ in afferent distribution and downstream sensitivity to matched local approximation errors. We introduce Context-Shaped Neuronal Differentiation (CSND), an offline conversion framework that specializes spiking phenotypes while preserving fixed population routing. CSND first groups compatible primitive instances by afferent distribution and downstream sensitivity. It then uses a Context-Aware Gated Neuron (CAGN) to allocate a fixed branch budget according to input frequency, local best-affine complexity, and downstream sensitivity. A BitWeave Neuron decodes bounded-order spike co-occurrences without increasing the simulation horizon, while Circuit-Aware Joint Refinement calibrates interacting populations within Softmax and normalization modules. Population assignments, routing rules, interval boundaries, and parameters are fixed before inference. Across four Qwen3.5 model scales and ten zero-shot tasks, CSND at $T=8$ improves mean accuracy by 0.98 percentage points and lowers perplexity on all 12 model-corpus pairs compared with Global-FS at $T=16$, while remaining within 0.12 percentage points of the artificial neural network (ANN) mean. On Qwen3.5-27B, CSND reaches 70.17% mean accuracy, 0.24 percentage points above the ANN.
