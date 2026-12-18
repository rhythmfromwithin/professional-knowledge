---
interest: medium
link: https://arxiv.org/abs/2612.23090
next_step: skim
priority: high
slack_ts: '1797569737.772819'
source: cs.CL - Computation and Language (NLP)
status: unread
title: 'PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement
  Learning'
---
# PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning
> 原文: [https://arxiv.org/abs/2612.23090](https://arxiv.org/abs/2612.23090)

arXiv:2612.23090v1 Announce Type: new
Abstract: Reinforcement learning for LLM agents is costly because trajectory collection requires repeated model generation and environment interaction. Partial rollouts from historical pre-error contexts avoid regenerating prefixes and concentrate exploration near failures, but their allocation must account for learning progress across failure modes and the changing relevance of historical contexts to the evolving policy. We propose PACE, a Progress-Aware Curriculum from Execution Feedback that combines hierarchical curriculum scheduling, skill-conditioned on-policy self-distillation, and error-incidence-weighted policy updates. PACE maintains a pool of pre-error contexts grouped by task type and diagnosed error type, then prioritizes categories with larger recent reductions in diagnosed error incidence. Within each selected category, it favors contexts with lower prefix policy drift, less recent reuse, and larger predictive entropy differences relative to the task's initial context. The current policy learns jointly from fresh partial and full-task rollouts using outcome advantages and skill-derived token-level advantages, with current category error incidence scaling their combination for local updates. Full-task rollouts preserve learning from initial states and continually refresh the error statistics and context pool. Experiments on ALFWorld, WebShop, and search-based question answering across two model sizes demonstrate the effectiveness of PACE.
