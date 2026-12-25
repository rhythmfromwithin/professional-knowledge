---
title: "Is Multimodal Robustness Really Multimodal? Auditing and Matching Modality Utility under Text Degradation"
source: "cs.CL - Computation and Language (NLP)"
link: https://arxiv.org/abs/2612.39838
priority: high
status: unread
interest: medium
next_step: skim
---
# Is Multimodal Robustness Really Multimodal? Auditing and Matching Modality Utility under Text Degradation
> 原文: [https://arxiv.org/abs/2612.39838](https://arxiv.org/abs/2612.39838)

arXiv:2612.39838v1 Announce Type: new
Abstract: Robust multimodal learning is commonly assessed by task performance under input degradation, yet similar errors can conceal different modality-use patterns. We identify this robustness-utility mismatch in multimodal sentiment analysis and introduce Robustness-Utility Matching via Interventions (RUMI). RUMI derives sample-wise supervision from the error differences between full, no-vision, and no-audio predictions of a fixed reference on the same degraded utterance. Visual-preservation and audio-restraint objectives, together with clean-path supervision, guide the backbone's native fusion predictor. On CMU-MOSI and CMU-MOSEI, RUMI improves degradation-adapted DCAF, with the largest gains under severe masking. Under matched training on three ASR transcript sources, RUMI outperforms both no-utility and randomized-selection controls. We also implement route-derived supervision on MMIM. Reference routes are discarded after training, retaining the original single-pass inference graph. Code: https://github.com/tqxia77/RUMI.
