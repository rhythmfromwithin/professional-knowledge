---
interest: medium
link: https://arxiv.org/abs/2612.08033
next_step: skim
priority: low
slack_ts: '1796813611.093589'
source: cs.HC - Human-Computer Interaction
status: unread
title: 'GazeSync: Reproducible Synchronization of Screen Interaction and Multi-Source
  Eye Tracking'
---
# GazeSync: Reproducible Synchronization of Screen Interaction and Multi-Source Eye Tracking
> 原文: [https://arxiv.org/abs/2612.08033](https://arxiv.org/abs/2612.08033)

arXiv:2612.08033v1 Announce Type: new
Abstract: Moving, zooming and rotating visual content change the relationship between screen gaze and the underlying stimulus. Delayed gaze samples must therefore be associated with the content transform at capture. We extend GazeSync into a standalone Python and TypeScript framework for reconstructing content-relative gaze during desktop and mobile manipulation of images, fixed-layout text and grouped content. It supports 2D points of gaze, 3D eye-origin rays, and independent monocular or binocular streams. Mouse, keyboard and touch controls combine translation, scaling and rotation within a common content coordinate system. The framework separates capture, input, presentation and receipt time, records the applied transform, and retains eye identity, geometry, uncertainty and missing data for replay. SDK-independent adapters preserve source cadence and confidence semantics. A reproducible synthetic matrix comprises 78 rate/context configurations and eight combined-motion configurations, totaling 113,586 observations across 30--240\,Hz displays, 30--2,000\,Hz gaze and nine initial viewport sizes. Both implementations select the reference capture frame in every case; maximum cross-language viewport disagreement is $4.55\times10^{-13}$ logical pixels. The implementation, structured diagnostics and replay tools are distributed through GitHub for instrumenting research applications.
