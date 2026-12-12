---
interest: medium
link: https://arxiv.org/abs/2612.13801
next_step: skim
priority: low
slack_ts: '1797085832.361609'
source: cs.SE - Software Engineering
status: unread
title: 'MiniMax Code: Harness Engineering for Agent Efficiency'
---
# MiniMax Code: Harness Engineering for Agent Efficiency
> 原文: [https://arxiv.org/abs/2612.13801](https://arxiv.org/abs/2612.13801)

arXiv:2612.13801v1 Announce Type: new
Abstract: Agent harnesses are often dismissed as thin wrappers around a model, yet running the same M4 checkpoint across eight mainstream coding harnesses on 230 tasks shows that while top-tier scores converge, per-task token cost varies nearly threefold. Because an agent that saves compute by exhausting its user merely shifts the bill into a human attention tax, we formulate whole-system efficiency -- accepted work per unit of scarce resource under a non-inferiority quality gate -- across three human-centered layers: Token Efficiency (eliminating quadratic context re-reading), Attention Efficiency (freeing developers from multi-window supervision via asymmetric model coordination), and Leverage Efficiency (packaging proven workflows into reusable skills, plugins, and Mini Apps that compound across tasks). Engineered across all three layers, MiniMax Code stands on the Pareto frontier -- matching Claude Code's frontier quality using 57% fewer tokens (less than half the token cost per task), with no harness scoring higher on fewer tokens -- and is open-sourced under the MIT license.
