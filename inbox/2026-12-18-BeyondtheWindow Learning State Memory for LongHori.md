---
interest: medium
link: https://arxiv.org/abs/2612.25314
next_step: skim
priority: medium
slack_ts: '1797569744.746159'
source: cs.CV - Computer Vision
status: unread
title: 'Beyond-the-Window: Learning State Memory for Long-Horizo Streaming and Interactive
  Video Generation'
---
# Beyond-the-Window: Learning State Memory for Long-Horizo Streaming and Interactive Video Generation
> 原文: [https://arxiv.org/abs/2612.25314](https://arxiv.org/abs/2612.25314)

arXiv:2612.25314v1 Announce Type: new
Abstract: Long-horizon video generation requires remembering more than the recent past. Autoregressive (AR) generators typically rely on bounded KV caches that discard older information, limiting visual consistency as generation continues. We present BeST (Beyond-the-Window State Memory), which complements local attention with a compact recurrent memory that preserves historical context beyond the attention window. BeST continuously updates this memory through joint associative learning with learnable proximity regularization, balancing new evidence against stored information without explicit decay. To effectively exploit the memory over extended generation, we first adapt it to a pretrained generator, then jointly optimize the generator and memory using distribution matching distillation (DMD). Our proposed mixed long-horizon training combines real-video-prefix continuations with self-generated streaming rollouts to mitigate distribution drift. Experiments on short-video, long-video, and interactive generation demonstrate improved visual quality and consistency while maintaining bounded memory cost. Project page: https://stopaimme.github.io/Beyond-the-Window/
