---
title: "SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller"
source: "cs.RO - Robotics"
link: https://arxiv.org/abs/2612.39819
priority: medium
status: unread
interest: medium
next_step: skim
---
# SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller
> 原文: [https://arxiv.org/abs/2612.39819](https://arxiv.org/abs/2612.39819)

arXiv:2612.39819v1 Announce Type: new
Abstract: Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly while concurrently coordinating independent actions across body parts. However, existing generator-tracker approaches still face two key limitations: kinematic motion generators struggle to jointly support streaming and multi-track composition directly in robot space without retargeting artifacts, while whole-body controllers often degrade on unfamiliar generated compositions and lack autonomous recovery from falls. We present Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller (SSPARC), a unified framework that translates online multi-track language timelines directly into physically executable whole-body humanoid motion. Our generator operates natively in humanoid motion space via a part-aware causal autoencoder and an interval-aware rectified-flow denoiser, refined with root-smoothness fine-tuning to suppress token-boundary discontinuities. To close the distribution gap between generated references and physical control, we augment the controller's motion library with streams from the frozen generator and train a single unified whole-body policy through a differentiable world model, integrating hidden-reference fall recovery with a fall-state curriculum. On HumanML3D-G1, our generator approaches ground-truth text alignment (R@3 of 0.866 vs. 0.876) and reduces FID by over $40\times$ relative to the strongest robot-native baseline (0.015 vs. 0.621). In physics simulation, SSPARC achieves 97.1% and 95.2% execution success on HumanML3D-G1 and BABEL-G1 with the lowest root-relative MPJPE (16.8 and 18.0 mm), and transfers zero-shot to a physical Unitree G1 for live streaming multi-track control, autonomous fall recovery, and motion resumption.
