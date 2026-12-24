---
interest: medium
link: https://arxiv.org/abs/2612.37777
next_step: skim
priority: medium
slack_ts: '1798091096.984599'
source: cs.CV - Computer Vision
status: unread
title: 'Painter''s GS: Progressive Residual Learning for Gaussian Splatting'
---
# Painter's GS: Progressive Residual Learning for Gaussian Splatting
> 原文: [https://arxiv.org/abs/2612.37777](https://arxiv.org/abs/2612.37777)

arXiv:2612.37777v1 Announce Type: new
Abstract: 3D Gaussian Splatting (3DGS) has become a widely adopted framework for novel view synthesis, offering real-time rendering with high reconstruction quality. However, a single set of Gaussians often leaves residual errors in view-dependent appearance, fine details, and the global brightness and color of the image. We present Painter's GS, a multi-layer framework that builds on any Gaussian splatting method and progressively reconstructs scenes from coarse structure to fine details. Inspired by the Painter's Algorithm, our method keeps each layer as a separate set of Gaussians. Each layer is rendered in its own pass and composited in image space, so a new layer is not occluded by the preceding layers and can focus on their residual errors. To effectively learn these residuals, we introduce an MLP-based color correction module with a zero-centered sigmoid activation and an error-driven Gaussian initialization strategy. Extensive experiments across multiple benchmarks demonstrate that our framework consistently improves diverse Gaussian splatting backbones without additional training iterations, establishing state-of-the-art performance.
