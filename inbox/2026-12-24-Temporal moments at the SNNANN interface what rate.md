---
interest: medium
link: https://arxiv.org/abs/2612.37888
next_step: skim
priority: low
slack_ts: '1798263031.321239'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: 'Temporal moments at the SNN-ANN interface: what rate readout loses in event-based
  vision'
---
# Temporal moments at the SNN-ANN interface: what rate readout loses in event-based vision
> 原文: [https://arxiv.org/abs/2612.37888](https://arxiv.org/abs/2612.37888)

arXiv:2612.37888v1 Announce Type: new
Abstract: Hybrid spiking-analog (SNN-ANN) event-camera pipelines run a spiking front-end in continuous time and invoke an analog head once per window on accumulated spikes. We formalise this handoff as a finite-dimensional linear sketch of a point process and show that the conventional choice can discard, in the worst case, exactly what event cameras exist to deliver. A leak-free integrate-and-fire front-end is count-determined, so rate readout can be blind to the sign of motion: we construct stimuli whose polarity-resolved count images are bit-identical across opposite directions, and membrane leak opens only a bounded timing channel, at most lambda\*T+1 spikes for a neuron conditioned on its own afferent counts. We propose the moment handoff (MoHI), phi\_k(t)=(t/T)^k, with three properties: K+1 cascaded leak-free integrators realise it with no additional interface spikes; affine time warps act on it linearly, through a triangular representation of Aff(1), so one per-window normalisation makes the interface speed- and onset-invariant, exactly in continuous time, up to discretisation in a discrete pipeline; and its truncation error follows polynomial rather than piecewise-constant approximation, a provable order separation from binning. Exact-sensor simulations reproduce the theory to machine precision. On DVS-Gesture, N-MNIST and CIFAR10-DVS, under time warps that retain every event, rate-readout accuracy varies by 0.000000 with per-seed-identical predictions, while binned interfaces lose up to 0.85 absolute and a frozen training-set whitening of the moment code loses 0.851. Interface traffic is identical across interfaces to every printed digit; at matched sketch width the accuracy ordering is dataset dependent: one win, one loss, one unresolved case.
