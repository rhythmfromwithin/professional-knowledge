---
interest: medium
link: https://arxiv.org/abs/2611.35124
next_step: skim
priority: medium
slack_ts: '1796139400.226659'
source: cs.RO - Robotics
status: unread
title: 'Argus: Toward Low-Drift Human Motion Tracking with Visual-Inertial Odometry
  Modules'
---
# Argus: Toward Low-Drift Human Motion Tracking with Visual-Inertial Odometry Modules
> 原文: [https://arxiv.org/abs/2611.35124](https://arxiv.org/abs/2611.35124)

arXiv:2611.35124v1 Announce Type: new
Abstract: Out-of-lab joint estimation systems primarily rely on IMUs, posing a significant challenge for long-term motion tracking due to drift. To explore this challenge, we present Argus, an open-source wearable for prototyping visual-inertial human motion tracking algorithms. Each Argus module is composed of a Raspberry Pi, battery, camera, and IMU, and can run local visual-inertial odometry (VIO) to estimate pose in real-time. An OpenSim inverse kinematics model is used to convert estimated bone poses to biological joint angles at 50 Hz. We demonstrate the performance of our pipeline with an augmented, off-the-shelf VIO algorithm and camera-based intermittent drift correction through feature matching. In a validation study using optical motion capture, we demonstrate an average angular RMSE of 0.88 degrees with drift rate of 0.19 degrees per minute in single-module tracking using a robot arm. In our initial biomechanical validation, we observed significant error reduction across four of eleven tested upper-limb range of motion exercises due to the ability to recover from poor orientation estimates using visual information. In a lower-limb drift study, we observed an insignificant drift of 0.20 degrees per minute, compared to 1.49 and 3.06 degrees per minute in IMU-only systems. These findings support the use of body-mounted cameras to significantly reduce pose tracking error in human motion estimation in the real world, and offer a platform for continued development of visual-inertial human motion tracking. Website: https://argus-wearable.github.io
