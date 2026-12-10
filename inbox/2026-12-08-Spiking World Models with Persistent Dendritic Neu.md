---
interest: medium
link: https://arxiv.org/abs/2612.08109
next_step: skim
priority: low
slack_ts: '1796911582.832099'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: Spiking World Models with Persistent Dendritic Neurons
---
# Spiking World Models with Persistent Dendritic Neurons
> 原文: [https://arxiv.org/abs/2612.08109](https://arxiv.org/abs/2612.08109)

arXiv:2612.08109v1 Announce Type: new
Abstract: Spiking neural network (SNN) world models approach the control performance of artificial neural network (ANN) world models, but they struggle to recall cues from the distant past. Our analysis traces this to two core problems of existing spiking neurons. In the evolution of the state over time, distant inputs leave traces that are too weak, and the times at which inputs occurred are hard to tell apart. In the spike readout, resetting the state at firing overwrites the stored memory. Inspired by the internal neural dynamics of biological dendrites, we propose PD-SWM, an SNN world model based on Persistent Dendritic Neurons (PDNs). Persistent Dendritic Memory (PDM) stores information in damped oscillating channels with diverse retention times and frequencies, and their phases mark when inputs occurred. A Normalized Write Gain (NWG) keeps distant traces strong enough to drive the readout. Stateless Somatic Readout (SSR) integrates the dendritic memory with the current input at every step and fires spikes without resetting the dendrites. On BSuite, Memory Maze and other partially observable benchmarks, PD-SWM surpasses other SNN world models in long-term memory and ANN world models in decisions that depend on long histories, while keeping its control performance. These results show that suitable internal dynamics of spiking neurons give SNN world models long-term memory. Project page: https://wxqnl.github.io/pdswm/
