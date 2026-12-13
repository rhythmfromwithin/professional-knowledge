---
interest: medium
link: https://arxiv.org/abs/2612.15592
next_step: skim
priority: low
slack_ts: '1797166741.783449'
source: cs.CR - Cryptography and Security
status: unread
title: Sink-Scoped Control and Recovery for LLM Agents under Indirect Prompt Injection
---
# Sink-Scoped Control and Recovery for LLM Agents under Indirect Prompt Injection
> 原文: [https://arxiv.org/abs/2612.15592](https://arxiv.org/abs/2612.15592)

arXiv:2612.15592v1 Announce Type: new
Abstract: Indirect prompt injection can redirect tool-using LLM agents toward unintended execution targets. Blocking unsafe actions may prevent misuse but also disrupt legitimate tasks, while trusted targets need not be task-correct. We present sink-scoped provenance-aware minting, a runtime that checks authority-bearing tool arguments and recovers rejected values through trusted-reference resolution or candidate-based state matching, without an external judge LLM. We evaluate the approach using ScopeBench, a controlled benchmark with simulated tools that separates fixed-action replay (SinkPoison) from live recovery under varying trusted-source conditions (RecoveryBoundary). Across five planners in SinkPoison, minting with recovery achieves 100.0% clean and attacked utility with 0.0% unsafe execution under supplied trusted mappings, whereas blocking-only policies eliminate task completion. In the three-planner live comparison, resolver access enables complete attacked utility, while state matching can select wrong but trusted targets despite zero malicious-target execution. In the evaluated no-source condition, execution is withheld at a clean-utility cost. These findings highlight the need to evaluate recovery through both task completion and target correctness.
