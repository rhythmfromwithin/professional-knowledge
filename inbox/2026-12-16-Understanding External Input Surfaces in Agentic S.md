---
interest: medium
link: https://arxiv.org/abs/2612.23098
next_step: skim
priority: low
slack_ts: '1797569739.793799'
source: cs.CR - Cryptography and Security
status: unread
title: 'Understanding External Input Surfaces in Agentic Systems: A Taint-Guided Study
  of OpenClaw'
---
# Understanding External Input Surfaces in Agentic Systems: A Taint-Guided Study of OpenClaw
> 原文: [https://arxiv.org/abs/2612.23098](https://arxiv.org/abs/2612.23098)

arXiv:2612.23098v1 Announce Type: new
Abstract: Agentic systems are reshaping human-computer interaction by allowing users to specify goals in natural language while the system plans and acts across tools, applications, and resources. As such systems gain real privileges, they correspondingly introduce real security risks. Prior work has studied threats such as prompt injection, tool misuse, and excessive agency, and has explored defenses such as access control and execution isolation. However, much of this understanding remains centered on interaction boundaries, leaving underexplored how untrusted external inputs are incorporated and become effective inside real agentic software. In this paper, we take OpenClaw as a representative agentic system and study external-input risk by tracing how externally controlled or externally influenced data reaches agent-relevant semantic sinks in a real implementation. We design a taint-guided workflow that identifies semantic sink classes for agent execution, recovers source-to-sink paths with customized interprocedural taint analysis, and traces how discovered surfaces are exercised during real runs. Our study shows that OpenClaw exposes a broader set of external input surfaces than a prompt-centric view would suggest, that these surfaces contribute unevenly during execution, and that risk-relevant paths and protection coverage are unevenly distributed. More broadly, by showing how untrusted inputs propagate through concrete software paths before shaping model-visible context, runtime state, or execution control, our results highlight the need for an implementation-grounded, software-engineering perspective on agent security.
