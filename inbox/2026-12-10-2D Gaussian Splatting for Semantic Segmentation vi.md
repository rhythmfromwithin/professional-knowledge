---
interest: medium
link: https://arxiv.org/abs/2612.13794
next_step: skim
priority: medium
slack_ts: '1797000106.423959'
source: cs.CV - Computer Vision
status: unread
title: 2D Gaussian Splatting for Semantic Segmentation via Discrete-to-Continuous
  Representation toward Boundary-Preserving Feature Upsampling
---
# 2D Gaussian Splatting for Semantic Segmentation via Discrete-to-Continuous Representation toward Boundary-Preserving Feature Upsampling
> 原文: [https://arxiv.org/abs/2612.13794](https://arxiv.org/abs/2612.13794)

arXiv:2612.13794v1 Announce Type: new
Abstract: High-quality semantic segmentation requires not only rich semantic understanding but also precise delineation of object boundaries. While prevailing methods rely on discrete feature representations that often lead to boundary misalignment, jagged contours, and blurry edges along complex contours,we present GSSeg, a novel semantic segmentation paradigm based on Gaussian Splatting that has been successfully applied to 3D scene reconstruction. Specifically, GSSeg reformulates the discrete feature space as continuous Gaussian fields, thereby rendering spatial continuity modeling to produce high-quality segmentation results. However, directly adapting 2DGS to existing pipelines suffers from the structural granularity loss in low-resolution features and the inherent low-pass limitations of Gaussian rendering. To address the insufficient structural granularity available for discrete-to-continuous transformation, we propose the cross-layer neighborhood interaction scheme utilizing alternating global scanning, which establishes cross-scale contextual cues to enhance adaptive Gaussian kernel generation. Additionally, addressing the inherent low-pass limitations of Gaussian rendering, we introduce spatial uncertainty-aware resampling driven by resolution bias estimation, which selectively compensates for high-frequency details attenuated during Gaussian rendering.Furthermore, we introduce an effective Gaussian kernel initialization strategy that approximates Gaussian radial basis function interpolation, ensuring model training stability. Comprehensive experiments on standard benchmarks, especially high-resolution matting-level dataset MaSS13K, demonstrate that GSSeg achieves state-of-the-art performance. The source code will be released at https://github.com/chichengfengxue/GSSeg.
