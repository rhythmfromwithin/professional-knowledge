---
interest: medium
link: https://arxiv.org/abs/2611.39025
next_step: skim
priority: medium
slack_ts: '1796245936.588619'
source: cs.DC - Distributed Computing
status: unread
title: 'RTWM: Real-Trace World Models for Multi-UAV Edge Computing Networks'
---
# RTWM: Real-Trace World Models for Multi-UAV Edge Computing Networks
> 原文: [https://arxiv.org/abs/2611.39025](https://arxiv.org/abs/2611.39025)

arXiv:2611.39025v1 Announce Type: new
Abstract: Multi-UAV mobile edge computing couples motion, bandwidth, CPU-frequency, and offloading decisions under stochastic arrivals and per-task deadlines. Because demand and user mobility evolve regardless of fleet actions, online control must separate what cannot be influenced from what can and replan in real time. Existing world-model controllers learn a single action-conditioned transition, spending capacity on exogenous variation that cannot change action rankings, and are usually validated on synthetic demand. This paper presents the real-trace world model (RTWM), a planning framework built around a trace-calibrated factorized world model for deadline-aware UAV edge computing, calibrated on three city-scale traces replayed at 10-minute resolution. Action-free ensembles forecast the demand field and representative-user dynamics; an action-conditioned component propagates service outcomes, queue backlogs, motion, and batteries for all candidate sequences over one shared exogenous rollout; and a reset-mean cross-entropy planner with ensemble-disagreement penalty and terminal value selects an action at every 600 s slot under fixed candidate, horizon, and CEM-iteration budgets. On regular days it has the highest observed mean deadline satisfaction in two of three cities and remains close elsewhere.
