---
interest: medium
link: https://arxiv.org/abs/2612.11769
next_step: skim
priority: medium
slack_ts: '1797000102.950959'
source: cs.CV - Computer Vision
status: unread
title: 'SARCache: Controlling Forecast Age in Diffusion Transformers'
---
# SARCache: Controlling Forecast Age in Diffusion Transformers
> 原文: [https://arxiv.org/abs/2612.11769](https://arxiv.org/abs/2612.11769)

arXiv:2612.11769v1 Announce Type: new
Abstract: Reducing inference cost is important for making large diffusion transformers practical, especially when faster generation must preserve the structure and details of the original output. Caching saves computation by reusing intermediate results. Predicting how those results change can improve reuse, but a recent trend may become unreliable before the cache needs to be refreshed. To address this issue, we introduce Staleness-Aware Residual Caching (SARCache), which separates how long to predict from when to recompute. The method predicts the change across the transformer stack for a limited number of steps, then reuses the latest observed change while updating the input projection and output head. With the same 13 full evaluations on Qwen-Image-2.1, a four-step prediction window reduces mean LPIPS by 29.2% relative to unbounded prediction and 15.1% relative to a predictor that holds its final forecast. All six paired comparisons across two confirmation schedules favor this policy. System measurements show useful speed-fidelity trade-offs, including 1.85x acceleration at LPIPS 0.0126. Transfer experiments show that the preferred window depends on the model and schedule. These findings support controlling prediction duration separately from cache refresh timing.
