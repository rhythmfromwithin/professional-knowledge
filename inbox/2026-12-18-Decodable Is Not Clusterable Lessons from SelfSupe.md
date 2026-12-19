---
interest: medium
link: https://arxiv.org/abs/2612.25262
next_step: skim
priority: low
slack_ts: '1797655700.779859'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: 'Decodable Is Not Clusterable: Lessons from Self-Supervised Spike Sorting'
---
# Decodable Is Not Clusterable: Lessons from Self-Supervised Spike Sorting
> 原文: [https://arxiv.org/abs/2612.25262](https://arxiv.org/abs/2612.25262)

arXiv:2612.25262v1 Announce Type: new
Abstract: Spike sorting assigns each spike to the neuron that fired it without knowing the number of neurons K, yet learned spike representations are developed and evaluated with K given. This misses what sorting needs, because decodable is not clusterable: with K unknown, clustering recovers a neuron only if its spikes form one dense region separated from its neighbours by a low-density gap. Holding the encoder, views, data and training schedule fixed, four self-supervised objectives differ by less than two points in linear-probe accuracy yet seventeen-fold in the number of correctly sorted neurons. We then design each component of a self-supervised representation against these requirements: (i) neuron-centred channel tokens, position augmentation and larger local views keep the spikes of a neuron connected under probe drift and low signal-to-noise ratio (SNR); (ii) a scale-only anti-collapse objective (VICReg) replaces contrastive learning, preserving the gaps between neurons instead of repelling spikes of the same neuron; and (iii) spike location, removed as a nuisance during encoding, is fused back at clustering time to separate neurons with similar waveforms. With K unknown, the representation recovers up to four times more neurons than established sorters and published learned representations. A brief unlabelled calibration on a new recording is enough for online sorting to match offline training on the full recording.
