---
interest: medium
link: https://arxiv.org/abs/2612.25156
next_step: skim
priority: low
slack_ts: '1797655698.371179'
source: econ.GN - General Economics (AI Economics)
status: unread
title: Are We Really Outperforming Analytical Control with Reinforcement Learning?
  A Simple Nonlinear Holding Law for Single-Line Bus Bunching
---
# Are We Really Outperforming Analytical Control with Reinforcement Learning? A Simple Nonlinear Holding Law for Single-Line Bus Bunching
> 原文: [https://arxiv.org/abs/2612.25156](https://arxiv.org/abs/2612.25156)

arXiv:2612.25156v1 Announce Type: cross
Abstract: This paper revisits the linear adaptive bus holding control framework with three modifications. First, we replace its deterministic dwell-time model with a more realistic M/G/1 boarding process in which passengers who arrive during dwelling can also board. Second, we shift control decisions from bus arrival times to ready-to-depart (RTD) times, the moment boarding is complete, so the control law uses the realized dwell time instead of predicting it. Third, we apply a nonlinear ramp function that keeps the computed holding time nonnegative, so the slack no longer has to be large to guarantee nonnegativity and instead becomes a free tuning parameter. The resulting control subsumes the classical adaptive controls in the literature as special cases. We prove finite-horizon probabilistic stability of the nonlinear RTD-based Simple Control under the coupled M/G/1 boarding model. We derive an explicit slack condition for this stability guarantee. We test these modifications in simulation on both an idealized homogeneous route and a route calibrated to bus line No. 8 in Chengdu, China. Our proposed nonlinear RTD control outperforms both the conventional linear arrival-based control and carefully tuned reinforcement learning agents, the latter even on the headway objective they are trained for. Within our nonlinear RTD framework, traditional schedule-based holding is generally Pareto efficient for schedule adherence despite using no real-time headway information. This contradicts the long-standing view that it is inferior to adaptive control. Therefore, we argue that the proposed nonlinear RTD-based holding controls, despite their simplicity, suffice for effective single-line bunching mitigation.
