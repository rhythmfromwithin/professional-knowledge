---
interest: medium
link: https://arxiv.org/abs/2612.15556
next_step: skim
priority: low
slack_ts: '1797166739.161139'
source: cs.DB - Databases
status: unread
title: 'Merge Without Measure: Entity Resolution and Deduplication in Six Agent-Memory
  Systems'
---
# Merge Without Measure: Entity Resolution and Deduplication in Six Agent-Memory Systems
> 原文: [https://arxiv.org/abs/2612.15556](https://arxiv.org/abs/2612.15556)

arXiv:2612.15556v1 Announce Type: new
Abstract: Six shipping agent-memory systems face the write-time identity decision that record linkage has studied since 1946; their mechanisms range from a rebuilt MinHash/LSH auto-merge pipeline to no conflict decision at all. This paper is a dated source review of the six at pinned versions, read from code, documentation, and maintainer threads. Every threshold examined is a hardcoded constant, not a value answerable to a stipulated false-link or false-non-link rate, a discipline in place since Fellegi and Sunter (1969). The systems that decide by LLM instead of threshold publish no error rate either. We introduce the Merge Accountability Criteria (MAC): does the system state an error rate for its identity decision, is a merge reversible from the system's own store, and is the threshold derived from a stated error budget. One mechanical predicate puts all six in scope. Of the sixteen applicable criterion-cells, fifteen are negative and one is partial: letta-code keeps every prior state in git but records no merge decision, a history with nothing to point at. We also examine LongMemEval's knowledge-update subset: its grading prompt accepts the superseded value alongside the new by design, and its 78 questions mix current-value with lookback questions. In a paired run of its own grader, "store both and rank the newer first" ties invalidation-as-deletion in aggregate (78.2% vs. 80.8%, p=0.83), and the tie is a cancellation: deletion wins the current-value stratum 11:0 and loses the lookback stratum 1:10, both significant. The challenge is falsifiable: name one agent-memory system at a pinnable version that publishes a false-merge rate at its threshold, or one that can reconstruct and undo a merge from its own store, or one hosted platform whose public documentation states such a rate. No memory system was run; every negative claim is scoped to the named systems, sources, and retrieval dates.
