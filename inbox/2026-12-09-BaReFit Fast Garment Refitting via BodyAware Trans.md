---
interest: medium
link: https://arxiv.org/abs/2612.11832
next_step: skim
priority: medium
slack_ts: '1796911584.836489'
source: cs.CV - Computer Vision
status: unread
title: 'BaReFit: Fast Garment Refitting via Body-Aware Transfer and Learned Refinement'
---
# BaReFit: Fast Garment Refitting via Body-Aware Transfer and Learned Refinement
> 原文: [https://arxiv.org/abs/2612.11832](https://arxiv.org/abs/2612.11832)

arXiv:2612.11832v1 Announce Type: new
Abstract: Garment refitting transfers an existing 3D garment from a source body to a target body, adapting its fit to the target shape and pose while preserving its original design and geometric details. Achieving efficient refitting across diverse garments and characters remains challenging, as existing methods often require costly per-instance optimization or rely on predefined garment templates and parametric human models. We introduce a two-stage garment refitting framework that couples a body-aware geometric initialization with a learned residual refiner. The body-aware initialization transfers the source garment to the target body using twist-aligned bone frames and body-fitted elliptical cylinders, accounting for skeletal variations and local body thickness. The refiner then predicts residual vertex displacements based on local garment geometry to resolve remaining interpenetrations and preserve fine-scale garment details. Together, these components enable high-quality refitting across diverse garments, body shapes, and poses with high efficiency. Furthermore, a user-controllable fit mask enables flexible, region-wise control over garment fit. Experiments demonstrate superior refitting quality compared to existing methods, while achieving an average speedup of 12.1 times over the best competing method.
