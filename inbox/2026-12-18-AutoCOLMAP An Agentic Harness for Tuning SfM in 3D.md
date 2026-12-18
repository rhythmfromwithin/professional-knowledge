---
title: "AutoCOLMAP: An Agentic Harness for Tuning SfM in 3D Gaussian Splatting"
source: "cs.CV - Computer Vision"
link: https://arxiv.org/abs/2612.25372
priority: medium
status: unread
interest: medium
next_step: skim
---
# AutoCOLMAP: An Agentic Harness for Tuning SfM in 3D Gaussian Splatting
> 原文: [https://arxiv.org/abs/2612.25372](https://arxiv.org/abs/2612.25372)

arXiv:2612.25372v1 Announce Type: new
Abstract: 3D Gaussian Splatting (3DGS) relies on Structure from Motion (SfM), typically COLMAP, to estimate camera poses. COLMAP has $\approx$100 parameters for feature extraction, matching, and incremental mapping. 3DGS pipelines rarely tune these parameters, and instead rely on default configurations or poses from the dataset/device when available. In this work, we introduce AutoCOLMAP, an agentic harness that automatically tunes COLMAP for each capture. The harness first diagnoses the capture by measuring image statistics and inspecting the capture's metadata. This diagnosis is then used to set an initial configuration and a search space. An LLM agent then explores this space, scoring each candidate configuration by training a short 3DGS run and evaluating it on held-out views. Empirically, on handheld mobile captures, e.g., ARKitScenes, ScanNet++, and MuSHRoom, AutoCOLMAP registers over 91% of frames and yields the best rendering quality among all COLMAP baselines across five 3DGS-based backbones.
