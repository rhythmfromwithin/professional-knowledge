---
interest: medium
link: https://arxiv.org/abs/2612.08167
next_step: skim
priority: high
slack_ts: '1796911581.669429'
source: cs.CL - Computation and Language (NLP)
status: unread
title: Learning Set-Valued Generation for Language Models through Structured Deliberation
  and Attribution
---
# Learning Set-Valued Generation for Language Models through Structured Deliberation and Attribution
> 原文: [https://arxiv.org/abs/2612.08167](https://arxiv.org/abs/2612.08167)

arXiv:2612.08167v1 Announce Type: new
Abstract: Reinforcement learning with verifiable rewards (RLVR) improves the reasoning capabilities of large language models through outcome-based supervision and has achieved substantial success on tasks with a single verifiable answer. However, some real-world reasoning tasks call for set-valued generation, which requires a language model to produce a collection whose contents and size depend on the input. Evaluation must account for both element correctness and collective properties such as coverage, redundancy, or diversity. In such settings, standard group relative policy optimization (GRPO), which assigns a homogeneous advantage to the entire reasoning trajectory, fails to distinguish the heterogeneous contributions of individual components. To address this limitation, we introduce \textbf{S}tructured \textbf{O}ptimization via \textbf{D}eliberation and \textbf{A}ttribution (SODA), which organizes deliberation around candidate proposal and selection decisions and assigns each decision credit according to its contribution to a task-defined utility. These credits are computed by rescoring candidate pools and selected sets under local edits, yielding differentiated training signals without additional policy rollouts or a learned critic. Experiments on set-valued question answering and clinical diagnosis tasks show that SODA consistently improves final-set quality over state-of-the-art methods, with ablations supporting the complementary gains from structured deliberation and fine-grained attribution.
