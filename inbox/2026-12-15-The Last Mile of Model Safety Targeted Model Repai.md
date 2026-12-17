---
interest: medium
link: https://arxiv.org/abs/2612.19057
next_step: skim
priority: high
slack_ts: '1797485421.038229'
source: cs.AI - Artificial Intelligence
status: unread
title: 'The Last Mile of Model Safety: Targeted Model Repair'
---
# The Last Mile of Model Safety: Targeted Model Repair
> 原文: [https://arxiv.org/abs/2612.19057](https://arxiv.org/abs/2612.19057)

arXiv:2612.19057v1 Announce Type: new
Abstract: An organization may depend on a foundation model that meets its requirements for capability, latency, infrastructure, and workflow integration, yet fails one bounded behavioral requirement. It then needs to correct the failed behavior without reopening behavior it has already tested and approved. We study targeted model repair: a controlled offline update to an existing checkpoint, evaluated against a specification of what must change and what must remain intact. We turn an audit or production finding into a scoped correction, regression-test the resulting checkpoint, and return it with the evidence needed to accept, revise, or reject it. We apply the workflow to two selectivity problems, multilingual safety and cybersecurity assistance. Both repairs improve their target and carry a cost elsewhere: the multilingual repair raises benign over-refusal and stereotype-confirming answers, and the cybersecurity repair refuses more legitimate security requests. A candidate is useful only when its effects on legitimate utility, capability, fairness, and linguistic behavior remain acceptable for the deployment in question.
