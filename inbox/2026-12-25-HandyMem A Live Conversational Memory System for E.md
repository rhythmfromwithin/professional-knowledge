---
interest: medium
link: https://arxiv.org/abs/2612.39825
next_step: skim
priority: high
slack_ts: '1798263037.886499'
source: cs.CL - Computation and Language (NLP)
status: unread
title: 'HandyMem: A Live Conversational Memory System for Edge Devices'
---
# HandyMem: A Live Conversational Memory System for Edge Devices
> 原文: [https://arxiv.org/abs/2612.39825](https://arxiv.org/abs/2612.39825)

arXiv:2612.39825v1 Announce Type: new
Abstract: AI assistants on phones should keep their memory of past conversations on the device, for privacy and offline use. Most memory systems write that memory with a language model as the conversation unfolds, and on a phone that writer shares one chip and one battery with the model that answers. We present HandyMem, an on-device memory with no LLM calls on its write path: it stores raw turns, resolves relative dates with rules, reranks retrieved turns with a cross-encoder, and answers with one call of a 1.7B reader. It runs end to end on an Android phone, an iPhone and a Raspberry Pi 5. It is far cheaper than memory written by a local LLM and, at a small reader with full evidence, not shown to be less accurate. A new turn is searchable moments after it arrives, even while the phone is answering, and storing a session costs a few joules, a fraction of what three published LLM writers cost on the same phone. On LoCoMo and a held-out benchmark, HandyMem outperforms at least nine of eleven local configurations of published systems, and still most even when they get its date resolver, a key component.
