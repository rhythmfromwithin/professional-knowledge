---
interest: medium
link: https://arxiv.org/abs/2612.08117
next_step: skim
priority: low
slack_ts: '1796813609.743539'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: 'EDICT: Event-Driven RRAM-CIM for Reliable Binarized Temporal Spiking Network
  Inference'
---
# EDICT: Event-Driven RRAM-CIM for Reliable Binarized Temporal Spiking Network Inference
> 原文: [https://arxiv.org/abs/2612.08117](https://arxiv.org/abs/2612.08117)

arXiv:2612.08117v1 Announce Type: new
Abstract: Time-to-first-spike (TTFS) spiking neural networks offer sparse computation, but translating this sparsity into hardware efficiency requires event-driven execution. This paper presents EDICT, an event-driven RRAM compute-in-memory (CIM) architecture for binarized temporal spiking neural networks. Binary synaptic weights are stored as differential RRAM conductance pairs, while CMOS logic performs membrane updates, threshold comparison, spike scheduling, and output decoding. Crossbar rows are activated only when valid presynaptic spike events occur, reducing unnecessary crossbar evaluations and peripheral activity. For a 784-600-10 BS4NN network evaluated on MNIST, activity-scaled NeuroSim estimates indicate latency and energy reductions of 3.94 and 3.89, respectively, compared with conventional time-stepped CIM execution using the same mapped layers. The selected configuration reports 99.96% classification accuracy, an estimated compute-engine energy of 372.9 nJ per inference, and a latency of 0.453 ms. Its estimated average power is 0.823 mW, compared with the reported 57.0 mW of the FPGA BS4NN core.
