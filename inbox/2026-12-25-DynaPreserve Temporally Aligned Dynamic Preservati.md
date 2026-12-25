---
interest: medium
link: https://arxiv.org/abs/2612.39810
next_step: skim
priority: medium
slack_ts: '1798176870.696759'
source: cs.CV - Computer Vision
status: unread
title: 'DynaPreserve: Temporally Aligned Dynamic Preservation for Text-Guided Multi-Human
  Motion Editing'
---
# DynaPreserve: Temporally Aligned Dynamic Preservation for Text-Guided Multi-Human Motion Editing
> 原文: [https://arxiv.org/abs/2612.39810](https://arxiv.org/abs/2612.39810)

arXiv:2612.39810v1 Announce Type: new
Abstract: Text-guided multi-human motion editing must follow language instructions while preserving source content unrelated to the requested change. This is challenging because preservation varies across time, body parts, and interacting participants, while source and edited motions may be temporally misaligned. We introduce DynaPreserve, a DTW-guided framework that represents preservation as a continuous unit-level plan specifying what to preserve, how strongly, and from which source time. DTW supervision over trajectory, body-part, and interaction units trains a source-text predictor to estimate preservation strengths and temporal alignments. The predicted plan warps the source onto the output timeline and guides diffusion through a feature-level preservation field, noisy-space soft overwrite, and text-conditioned preserve guidance. We further introduce DualEdit, adding 10,410 fine-grained dyadic editing triplets to InterEdit3D for a total of 15,571 triplets. Experiments on both datasets demonstrate improved source preservation, target alignment, and motion quality. The dataset and code will be publicly released.
