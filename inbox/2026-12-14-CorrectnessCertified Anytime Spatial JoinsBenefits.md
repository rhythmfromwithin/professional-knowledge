---
interest: medium
link: https://arxiv.org/abs/2612.17368
next_step: skim
priority: low
slack_ts: '1797362194.063349'
source: cs.DB - Databases
status: unread
title: Correctness-Certified Anytime Spatial Joins-Benefits, Limits, and Cache Reuse
---
# Correctness-Certified Anytime Spatial Joins-Benefits, Limits, and Cache Reuse
> 原文: [https://arxiv.org/abs/2612.17368](https://arxiv.org/abs/2612.17368)

arXiv:2612.17368v1 Announce Type: new
Abstract: Interactive geographic analyses need usable spatial-join answers before exact polygon refinement finishes. This paper studies CERTIJOIN, an interruption-safe execution protocol that maintains deterministic lower and upper bounds on the number of intersecting candidate pairs. Each pair follows a conservative oriented-bounding-box, convex-hull, and exact-geometry ladder. A learned scheduler, trained with leave-one-county-out supervision, may reorder or skip refinement actions, but it never predicts truth; only sound certificates or the exact GEOS predicate change the bounds. Exact decisions are cached across related pan, zoom, or filter queries. We evaluate five seeded samples from each of three 2025 United States Census TIGER/Line AREAWATER county datasets under four displacement regimes, yielding 60 workloads and 24,109 candidate pairs. Every recorded interval contains the exact answer, with zero certificate violations. The result is deliberately negative: CERTIJOIN reaches 10 percent relative bound width in 23.57 milliseconds on average, versus 15.50 milliseconds for a vertex-count-ordered exact baseline, and its normalized bound area is worse. An unattainable oracle reaches 13.11 milliseconds, showing headroom but not a deployable advantage. In contrast, reusing exact pair decisions across overlapping queries provides a 1.68-fold speedup. These findings delineate when certified refinement helps and establish guardrails for future schedulers.
