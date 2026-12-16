---
interest: medium
link: https://arxiv.org/abs/2612.17494
next_step: skim
priority: low
slack_ts: '1797420916.429299'
source: cs.SE - Software Engineering
status: unread
title: 'Scaling Engineering Judgment at Roblox: Building Safe Autonomy into AI Code
  Review'
---
# Scaling Engineering Judgment at Roblox: Building Safe Autonomy into AI Code Review
> 原文: [https://arxiv.org/abs/2612.17494](https://arxiv.org/abs/2612.17494)

arXiv:2612.17494v1 Announce Type: new
Abstract: AI coding agents are making software dramatically cheaper and faster to write, shifting the engineering bottleneck from generating changes to knowing which ones to trust. That challenge is especially acute at Roblox's scale, where every change ships toward a live platform serving 138 million daily active users, millions of creators, and infrastructure moving over 18 trillion messages a day.
To meet that challenge, we built our AI code review agent as a platform that lets every team encode its own standards and risk boundaries, scaling their engineering judgment to every pull request. It has since reviewed more than 400,000 pull requests spanning more than 350 million lines of code, and it now performs over 30,000 reviews every week across thousands of repositories. Engineers act on 73% of its findings, 91% of its clean sign-offs hold up, and it has autonomously landed more than 15,000 pull requests under engineer-defined guardrails. In this paper, we share what we learned along the way: how we measure review judgment rigorously, adapt an AI reviewer across diverse codebases, separate code correctness from blast radius to govern autonomous merges safely, and engineer the serving stack to cut average review cost by more than 86% while improving median latency 3x.
