---
interest: medium
link: https://arxiv.org/abs/2612.17522
next_step: skim
priority: medium
slack_ts: '1797420917.764069'
source: cs.RO - Robotics
status: unread
title: What Does GPT-6-Astra Score When Nothing Is Tailored to a Benchmark?
---
# What Does GPT-6-Astra Score When Nothing Is Tailored to a Benchmark?
> 原文: [https://arxiv.org/abs/2612.17522](https://arxiv.org/abs/2612.17522)

arXiv:2612.17522v1 Announce Type: new
Abstract: When a general-purpose model controls a robot in simulation, its score can reflect the model's decisions, the tools supplied by its harness, and access to simulator state that a physical robot would have to infer from sensors. We built starRoboEval to run each benchmark as a service on a separate host. The agent receives task instructions, camera images and robot state. The service executes the agent's actions and evaluates success. We used this interface to test the Native GPT-6-Astra Policy across 14 simulation benchmarks spanning tabletop manipulation, household tasks, whole-body control and navigation. The policy used the same prompt and decision loop throughout, with no demonstrations or benchmark-specific tuning. It scored below the published reference on 11 of the 12 benchmarks with a reference result, including 34.5% versus 99.9% on LIBERO and 20.0% versus 68.9% on RoboDojo. Navigation was the exception. On VLN-CE, the policy reached the goal on 314 of 373 routes (84.2%), compared with a published 83.0% averaged over three runs on a fixed 100-route subset. These results provide a baseline for measuring how changes to an agent's harness affect performance under the same benchmark conditions.
