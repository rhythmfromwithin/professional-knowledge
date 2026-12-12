---
interest: medium
link: https://arxiv.org/abs/2612.13816
next_step: skim
priority: medium
slack_ts: '1797085829.916229'
source: cs.CV - Computer Vision
status: unread
title: 'From Appearance to Motion: A Confound-Aware, Pose-Based Framework for Front-Foot
  No-Ball Detection in Grassroots Cricket'
---
# From Appearance to Motion: A Confound-Aware, Pose-Based Framework for Front-Foot No-Ball Detection in Grassroots Cricket
> 原文: [https://arxiv.org/abs/2612.13816](https://arxiv.org/abs/2612.13816)

arXiv:2612.13816v1 Announce Type: new
Abstract: Front-foot no-ball adjudication is routine in professional cricket, where multi-camera rigs and high frame rates make the call straightforward. Grassroots cricket has none of that, and the deliveries are recorded on a single phone from the side, at low resolution, against cluttered backgrounds. We study this setting across three stages that move from what a picture looks like toward what actually happens on the pitch. First, we build an explainable deep ensemble over region-of-interest crops, combining four convolutional backbones through a stacking meta-learner, and reach an area under the curve of 0.864 on a large augmented test. SHAP and LIME suggest the models lean on scene context as much as on the foot. We then test that suspicion directly. On a balanced set of 83 labelled still images, a pose-geometry classifier that uses only stride and foot placement reaches an area under the curve of 0.777, but a classifier built from nothing but colour histograms reaches 0.756 on the same images. The still frames are therefore separable by background alone, so single-frame accuracy on this data cannot be read as evidence that a model has learned the rule. This motivates a video pipeline that tracks the bowler at 60 frames per second, finds every delivery from the foot-separation signal, locates the front foot at the plant, and judges it against the popping crease. On six continuous clips the detector recovers all 38 deliveries with no false alarms, and the geometric decision separates clear no-balls from legal deliveries with per-clip area under the curve up to 1.00, routing marginal deliveries to human review. The work reframes a familiar classification task as a detection and geometry problem, and it is explicit about where single-frame appearance ends and motion has to begin.
