---
interest: medium
link: https://arxiv.org/abs/2611.35142
next_step: skim
priority: medium
slack_ts: '1796245922.720929'
source: cs.DC - Distributed Computing
status: unread
title: 'SOMA: Transactional Migration of Live Python Sessions Across Heterogeneous
  Runtimes'
---
# SOMA: Transactional Migration of Live Python Sessions Across Heterogeneous Runtimes
> 原文: [https://arxiv.org/abs/2611.35142](https://arxiv.org/abs/2611.35142)

arXiv:2611.35142v1 Announce Type: new
Abstract: Stateful Python workloads accumulate hours of in-memory state bound to their initial runtime. When resource needs change or a runtime is reclaimed, continuing elsewhere requires preserving or rebuilding that state. We present SOMA, a session-oriented migration abstraction for Python workloads that preserves supported application state while transferring execution authority across heterogeneous runtimes, without periodic checkpointing or recomputation. Its mechanism reconstructs a portable capsule of namespace, files, and environment, preserves object and storage relationships, and commits each move transactionally. For planned moves, no acknowledged work is lost and an aborted migration leaves the source serving. The capsule substrate has supported 15K+ Clusy Notebook sessions and 2K+ Python jobs in Portal. Production spot jobs achieved average compute savings above 41% relative to equivalent on-demand machines. Matching hardware to each phase cuts measured job costs by up to 70%. Sharing a GPU between two sessions raises training utilization from 50% to 90%; migration to a larger GPU lets jobs continue after memory exhaustion.
