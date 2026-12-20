---
interest: medium
link: https://arxiv.org/abs/2612.27524
next_step: skim
priority: low
slack_ts: '1797741481.674589'
source: cs.DB - Databases
status: unread
title: Optimal Optimization of Optimal Joins
---
# Optimal Optimization of Optimal Joins
> 原文: [https://arxiv.org/abs/2612.27524](https://arxiv.org/abs/2612.27524)

arXiv:2612.27524v1 Announce Type: new
Abstract: There has been renewed interest in instance-optimal join algorithms for acyclic queries, as well as efforts to make them more practical. Execution of these algorithms is typically guided by a join tree. A query may have many different join trees, and any of them guarantees the optimal asymptotic complexity, yet choosing a good tree remains crucial for practical performance. In this paper, we present $O\_3$, a linear-time algorithm that constructs an optimal join tree for any $\alpha$-acyclic query. We implement $O\_3$, its helper algorithms and the techniques to handle outer joins as the Efficient Semi-join Planner (ESP) in DuckDB while keeping the downstream executors as-is. Our experiments compare ESP and standalone $O\_3$ with prior algorithms on standard benchmarks containing small queries, as well as synthetic ones spanning millions of relations. ESP speeds up query optimization by orders of magnitude on the large queries, and standalone $O\_3$ plans million-relation queries within one second. On the small queries, ESP shows no regression against the baselines in the end-to-end time comprising optimization and execution.
