---
interest: medium
link: https://arxiv.org/abs/2612.37907
next_step: skim
priority: low
slack_ts: '1798176866.668119'
source: cs.DB - Databases
status: unread
title: 'JITHub: An Adaptive, Low-Latency, and Portable Query Compilation Framework'
---
# JITHub: An Adaptive, Low-Latency, and Portable Query Compilation Framework
> 原文: [https://arxiv.org/abs/2612.37907](https://arxiv.org/abs/2612.37907)

arXiv:2612.37907v1 Announce Type: new
Abstract: Compiling database queries into compact and efficient machine code yields excellent performance. However, query compilation still suffers from three limitations: (1) machine code is specialized to a static plan with inaccurate cardinality estimation, (2) heavy query compilation overhead often exceeds the query execution time and hinders opportunities for dynamic plan adjustments during runtime, and (3) query compilers are tightly coupled to their host engine, causing significant system complexity in implementing them for different DBMSs. To address these challenges, we propose JITHub, a portable framework that uses runtime statistics to optimize query compilation adaptively while reducing compilation latency. To demonstrate portability, we integrate JITHub with two widely used DBMS engines, DuckDB and PostgreSQL, and evaluate it on the Join Order Benchmark (JOB) and the Decision Support Benchmark (DSB). JITHub speeds up PostgreSQL by 3.05x on JOB and 1.65x on DSB, and DuckDB by 2.0x on JOB and 1.08x on DSB, demonstrating the effectiveness of JITHub in accelerating query execution while amortizing the compilation overhead.
