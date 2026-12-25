---
interest: medium
link: https://arxiv.org/abs/2612.37775
next_step: skim
priority: medium
slack_ts: '1798176865.155659'
source: cs.CV - Computer Vision
status: unread
title: 'EverMem: Online Updating and Evolving World States for Long Video Generation'
---
# EverMem: Online Updating and Evolving World States for Long Video Generation
> 原文: [https://arxiv.org/abs/2612.37775](https://arxiv.org/abs/2612.37775)

arXiv:2612.37775v1 Announce Type: new
Abstract: Long-video generation requires a persistent world state, meaning that previously realized changes should be preserved, while ongoing dynamic processes should evolve even when they are not observed. However, maintaining both behaviors is challenging. Previous memory schemes such as keyframe memories entangle subject states within historical observations, while global references lack updates from generated outcomes. In this paper, we introduce EverMem, an online world-state memory framework that integrates observed changes and off-screen evolution for multi-shot long-video generation. Specifically, a graph memory organizes visual references and textual states for characters and scenes, along with their relationships. It is updated online after each new clip is generated, selectively refreshing or retaining these states. Meanwhile, agent-guided auxiliary video rollouts advance the off-screen world while it remains unobserved. Subsequent clips are then conditioned on world states that incorporate both visible states and off-screen evolution. To evaluate this behavior across repeated scene visits, we further introduce Revisit-Bench, comprising 64 narratives and 768 shots. Extensive experiments demonstrate improved cross-scene consistency and state maintenance over other baselines.
