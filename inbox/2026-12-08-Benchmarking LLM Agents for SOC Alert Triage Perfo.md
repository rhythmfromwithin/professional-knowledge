---
interest: medium
link: https://arxiv.org/abs/2612.08243
next_step: skim
priority: low
slack_ts: '1796813608.173839'
source: cs.CR - Cryptography and Security
status: unread
title: 'Benchmarking LLM Agents for SOC Alert Triage: Performance and Failure Modes'
---
# Benchmarking LLM Agents for SOC Alert Triage: Performance and Failure Modes
> 原文: [https://arxiv.org/abs/2612.08243](https://arxiv.org/abs/2612.08243)

arXiv:2612.08243v1 Announce Type: new
Abstract: Tool-using large language model (LLM) agents are being explored for security operations, yet how different reasoning strategies perform and fail in end-to-end security operations center (SOC) alert triage remains unclear. A detector alert rarely contains enough context to resolve a case. The agent must retrieve surrounding telemetry and judge when it has enough information to dismiss the alert or escalate it to an analyst. An evaluation must therefore begin with the alert and examine both what the agent retrieves and when it ends the investigation. We introduce Alert-Bench, an interactive benchmark in which each investigation begins with one detector-generated alert and no predefined investigation question or preselected telemetry records. The agent searches surrounding telemetry through a fixed tool interface and returns a dismiss-or-escalate decision when it considers the investigation complete. The benchmark records the investigation trajectory. With the alerts, task instructions, tools, and telemetry access held fixed, we compare five tool-using configurations with three models on two multi-stage attack scenarios, in 24,960 investigations over 1,664 alerts. No configuration is best across models and scenarios, and a configuration that revises its initial decision is last in five of the six model-scenario pairs. Greater computational effort does not correspond to better triage. Attack-related alerts are dismissed more often as queries return more empty results. When revision changes a decision, it usually overturns a correct one. Yet only one of 325 attacks is missed by every configuration and model, showing that failures differ across reasoning strategies. These findings indicate that alert-triage evaluation should examine investigation trajectories alongside final decisions.
