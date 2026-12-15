---
interest: medium
link: https://arxiv.org/abs/2612.19071
next_step: skim
priority: medium
slack_ts: '1797362208.855339'
source: cs.DC - Distributed Computing
status: unread
title: 'Signed but Stale: Selective-Rollback Attacks on Benign Distributed Agent Teams'
---
# Signed but Stale: Selective-Rollback Attacks on Benign Distributed Agent Teams
> 原文: [https://arxiv.org/abs/2612.19071](https://arxiv.org/abs/2612.19071)

arXiv:2612.19071v1 Announce Type: new
Abstract: Agent teams exchange plans and configurations through relays, brokers, caches, and wireless links they do not control. A signature shows a receiver who produced an artifact and that no byte changed, but not whether it has since been replaced. We study selective rollback, a network-only attack in which an intermediary suppresses a replacement and leaves its validly signed predecessor visible, so benign agents act on superseded state without seeing a forgery, duplicate, or sequence gap. For context, we find that in paired replay of model-generated configurations for 20 held-out tasks from four networking projects, withholding the replacement raises incorrect actions from 1 to 16 tasks, and the other four old artifacts already have correct action fields. Thus, we ask what a receiver must learn before acting, from whom, and at what communication cost. We prove that no rule based only on delivered history can avoid every stale action without refusing current ones. Motivated by this, we propose FreshCheck : just before a consequential action, a nonce-bound query asks the honest state owner whether the artifact's requirement version is current, without requiring a central artifact server. The check bounds how long a promoted artifact may have been superseded. Our experiments show that FreshCheck matches the full completion of a central synchronization server kept beside direct agent-to-agent delivery, using less than 50% of its synchronization bytes (compressed messages, no background load or interruption).
