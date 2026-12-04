---
interest: medium
link: https://arxiv.org/abs/2612.00050
next_step: skim
priority: medium
slack_ts: '1796345277.459409'
source: cs.CV - Computer Vision
status: unread
title: 'KV-SLAM: Real-Time SLAM via Flexible KV Caching'
---
# KV-SLAM: Real-Time SLAM via Flexible KV Caching
> 原文: [https://arxiv.org/abs/2612.00050](https://arxiv.org/abs/2612.00050)

arXiv:2612.00050v1 Announce Type: new
Abstract: We present KV-SLAM, a real-time monocular dense SLAM system built around flexible key-value (KV) caching with an off-the-shelf geometry model. A bounded local cache supports frame-level tracking, while a persistent global keyframe map retains a longer history. When the cache lacks sufficient geometric support, KV-SLAM selects views from the global map. It rebuilds the cache from these views if they suffice. Otherwise, it adds the current frame as a keyframe and builds the cache from both. This design enables continued localisation in mapped regions while controlling keyframe growth. KV-SLAM achieves state-of-the-art performance across indoor and outdoor benchmarks and runs at approximately 35 FPS end-to-end on 7-Scenes using a single consumer GPU.
