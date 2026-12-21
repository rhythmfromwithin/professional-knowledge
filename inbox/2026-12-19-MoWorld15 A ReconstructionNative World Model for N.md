---
interest: medium
link: https://arxiv.org/abs/2612.27264
next_step: skim
priority: medium
slack_ts: '1797829400.400229'
source: cs.CV - Computer Vision
status: unread
title: 'MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds'
---
# MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds
> 原文: [https://arxiv.org/abs/2612.27264](https://arxiv.org/abs/2612.27264)

arXiv:2612.27264v1 Announce Type: new
Abstract: Building interactive and simulation-ready 3D worlds from limited observations is a central goal of world models. Prevailing video generation-centered methods constrain spatial consistency, geometric fidelity, and inference costs. In this work, we introduce a reconstruction-native world model, MoWorld-1.5, which unifies generative observation expansion and explicit 3D reconstruction, producing a persistent, navigable, and renderable spatial representation rather than transient video frames. Specifically, MoWorld-1.5 is realized through a multi-stage pipeline. First, we perform World Prior Initialization with MoPano-360 to enhance panorama fidelity and object richness, laying the foundation for the initial structure of the 3D scene. Next, MoLM carries out World Interpretation, grounding the world in semantic understanding and reasoning, upon which MoNav plans exploratory World Navigation. Then, in World Generation, we upgrade the geometric memory mechanism of MoWorld to explicitly enforce cross-view spatial consistency, expanding into unobserved regions. Finally, MoSpace performs World Reconstruction, lifting world observations into a 3D Gaussian Splatting representation with outlier correction, supporting real-time rendering. Extensive experiments across benchmarks show that MoWorld-1.5 delivers strong performance while achieving lower deployment costs than both open-source and commercial methods.
