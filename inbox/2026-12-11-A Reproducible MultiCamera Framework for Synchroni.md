---
interest: medium
link: https://arxiv.org/abs/2612.15574
next_step: skim
priority: medium
slack_ts: '1797166734.787139'
source: cs.CV - Computer Vision
status: unread
title: A Reproducible Multi-Camera Framework for Synchronized Video Acquisition, Calibration,
  3D Human Pose Reconstruction, and Markerless Gait Analysis
---
# A Reproducible Multi-Camera Framework for Synchronized Video Acquisition, Calibration, 3D Human Pose Reconstruction, and Markerless Gait Analysis
> 原文: [https://arxiv.org/abs/2612.15574](https://arxiv.org/abs/2612.15574)

arXiv:2612.15574v1 Announce Type: new
Abstract: Quantitative gait analysis provides objective measures of human locomotion that are useful in biomechanics, rehabilitation, mobility assessment, and movement research. Conventional three-dimensional motion-capture systems provide accurate measurements but require specialized laboratory infrastructure, calibrated capture volumes, reflective markers, and dedicated hardware. We present a reproducible markerless multi-camera framework that integrates synchronized video acquisition, camera calibration, two-dimensional human pose estimation, confidence-aware multi-view triangulation, three-dimensional reconstruction, temporal quality control, and quantitative gait analysis within a single traceable workflow. The current implementation uses two USB cameras and preserves intermediate calibration, timing, keypoint-confidence, and reprojection information so that errors can be localized across the measurement chain rather than assessed only from the final 3D skeleton. We evaluated the system at the camera-calibration, temporal-synchronization, geometric-reconstruction, human-pose-reconstruction, and gait-analysis levels. Intrinsic calibration produced sub-pixel reprojection errors, software-level temporal correspondence remained within one nominal frame for all analyzed pairs, and level walking produced a continuous metric 3D trajectory from which preliminary spatiotemporal gait variables were extracted. A stair-descent trial provided an additional physical-scale diagnostic. The principal contribution is the reproducible integration and staged validation of the complete acquisition-to-gait-analysis pipeline, providing a practical basis for extensions involving additional cameras, inertial sensors, and more complex locomotor tasks.
