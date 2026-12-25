---
title: "RuleDiag: Multi-Agent Microservice Alert Diagnosis Guided by Executable Rules"
source: "cs.DC - Distributed Computing"
link: https://arxiv.org/abs/2612.39834
priority: medium
status: unread
interest: medium
next_step: skim
---
# RuleDiag: Multi-Agent Microservice Alert Diagnosis Guided by Executable Rules
> 原文: [https://arxiv.org/abs/2612.39834](https://arxiv.org/abs/2612.39834)

arXiv:2612.39834v1 Announce Type: new
Abstract: Production systems use alert rules to monitor service health and notify on-call engineers to troubleshoot and diagnose alerts when predefined conditions are met. These rules encode executable knowledge about monitored entities, metric transformations, temporal conditions, and failure predicates. However, an emitted alert event does not reveal the active trigger branch, representative metric, or degradation onset required for root-cause analysis. Existing methods typically assume that these diagnostic inputs are already known, thereby overlooking the alert knowledge embedded in the rules themselves. We present RuleDiag, a multi-agent framework that grounds executable rule knowledge in runtime observations to construct an event-specific alert anchor. It then uses Topology-Aware Heterogeneous Metric Association (THMA) and controlled parallel investigation to identify alert-relevant evidence and rank root causes. We evaluate RuleDiag on 318 real-world production alerts from a large-scale online service platform. With GPT-5.4 as the backbone model, RuleDiag achieves 0.855 Acc@1 and 0.925 Acc@3, with an average end-to-end diagnosis time of 164.7 seconds. RuleDiag has also been deployed in production for three months, achieving an online Acc@1 of up to 84.3% and helping on-call engineers reduce their diagnosis time by 50% on average.
