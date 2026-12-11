---
interest: medium
link: https://arxiv.org/abs/2612.11831
next_step: skim
priority: low
slack_ts: '1797000091.491589'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: 'Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic
  Design'
---
# Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design
> 原文: [https://arxiv.org/abs/2612.11831](https://arxiv.org/abs/2612.11831)

arXiv:2612.11831v1 Announce Type: new
Abstract: Large language model-driven automated heuristic design (LLM-AHD) discovers executable heuristics for combinatorial optimization directly in program space. However, prevailing LLM-AHD frameworks provide only instance-level scalar fitness to the language model, obscuring which local decisions actually cause optimality gaps. Recent approaches that query pre-trained deep reinforcement learning (DRL) teachers refine the feedback granularity, but incur substantial problem-specific training and online inference overhead. Targeting the practical setting of few-shot, low-cost offline demonstrations, we propose CF-AHD, a counterfactual-feedback evolutionary framework. Before code generation, CF-AHD leverages a handful of small-scale offline reference solutions and applies lightweight counterfactual interventions that locally override candidate decisions while holding the rest of the candidate heuristic fixed. By directly measuring the resulting improvement in the true objective, CF-AHD filters and ranks high-gain divergences ($\Delta > 0$) to guide the LLM in formulating scale-invariant hypotheses, which are then evolved under complementary evolution with validation-based early stopping. Across Job Shop Scheduling (JSSP), Capacitated Vehicle Routing (including real-world CVRPLib X), and 1D Online Bin Packing (3D-OOD), CF-AHD consistently outperforms fixed-budget EoH, ReEvo, and standard LACE in fewer rounds while achieving over $2.5\times$ higher sample efficiency.
