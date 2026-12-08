---
interest: medium
link: https://arxiv.org/abs/2612.08096
next_step: skim
priority: medium
slack_ts: '1796726441.180599'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: 'Wireless Reservoir Computing: The Multipath Channel as a Physical Reservoir
  Programmed by Channel State Information'
---
# Wireless Reservoir Computing: The Multipath Channel as a Physical Reservoir Programmed by Channel State Information
> 原文: [https://arxiv.org/abs/2612.08096](https://arxiv.org/abs/2612.08096)

arXiv:2612.08096v1 Announce Type: new
Abstract: Wireless receivers undo the channel, coherent over-the-air computation inverts it, and programmable surfaces reshape it. We instead use the unmodified multipath channel as the reservoir of a reservoir computer for edge inference. Propagation is a fixed, random, fading-memory linear recurrent network. Square-law energy detectors supply the quadratic readout: their energies are exact random projections of the second-order lag statistics of the transmitted signal. This reservoir changes with every movement, so channel state information (CSI) fixes the readout in closed form: one encoder and head, trained once on a lifted-model twin, serve unseen channels without labels over the air. Energy-only pilots identify the reservoir without a coherent receive chain, and channel evolution, which ages the programmed readout, also supplies computing diversity. We derive the reservoir's computing capacity, which grows with receive branches, signal-to-noise ratio and delay spread. In chip-rate simulations with 16 antennas at 20 dB over unseen tapped-delay-line channels, machine-condition monitoring reaches 95.0% accuracy on simulated and about 99% on recorded vibration data. This matches readouts trained with 600 labels per channel, at 3.7% pilot and reference airtime with coherent pilots or 45% with energy-only pilots, up to 0.3 Hz of Doppler. Readouts pooled across channels without CSI reach at most 73%. In the evaluated configuration, these architectural benefits require 7.6 to 10.6 times the airtime and 11 to 15 times the energy of sending the features digitally, 16 antennas instead of one, and more frequent coherent pilots for faster channel variation.
