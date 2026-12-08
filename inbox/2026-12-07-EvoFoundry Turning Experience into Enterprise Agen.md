---
interest: medium
link: https://arxiv.org/abs/2612.06629
next_step: skim
priority: low
slack_ts: '1796726423.736249'
source: cs.SE - Software Engineering
status: unread
title: 'EvoFoundry: Turning Experience into Enterprise Agent Capability'
---
# EvoFoundry: Turning Experience into Enterprise Agent Capability
> 原文: [https://arxiv.org/abs/2612.06629](https://arxiv.org/abs/2612.06629)

arXiv:2612.06629v1 Announce Type: new
Abstract: Enterprise agents need to learn from operation: failures should improve subsequent attempts, and accumulated verified experience should strengthen the underlying model. We present EvoFoundry, a two-stage framework connecting these forms of learning. Experience-guided execution converts a failed trajectory and its feedback into a lesson for a new attempt with unchanged model parameters. Experience consolidation accumulates selected verified successful and corrective trajectories for batch low-rank adaptation (LoRA), aiming to make better behavior available on the initial attempt. We evaluate both mechanisms on a Terminal-Bench 2.0. Without parameter updates, failure-guided retry raises historical GPT-5.6-sol success from 76% to 86% and GPT-6.1-sol from 80% to 92%. Across three selected Qwen checkpoints, LoRA improves initial success by 2-4 percentage points; combining LoRA with retry yields the highest within-model success rates, at 68%, 74%, and 56%. These are single-run, in-domain development results with assisted lesson preparation and checkpoint selection on the same tasks. They provide initial evidence for complementary learning mechanisms: experience can guide execution before retraining and, once curated into examples, be consolidated into model capability. Autonomous learning over repeated production cycles remains a deployment objective.
