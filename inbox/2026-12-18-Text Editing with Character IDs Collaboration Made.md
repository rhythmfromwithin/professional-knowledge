---
interest: medium
link: https://arxiv.org/abs/2612.25200
next_step: skim
priority: low
slack_ts: '1797741474.293519'
source: cs.DB - Databases
status: unread
title: 'Text Editing with Character IDs: Collaboration Made Simple'
---
# Text Editing with Character IDs: Collaboration Made Simple
> 原文: [https://arxiv.org/abs/2612.25200](https://arxiv.org/abs/2612.25200)

arXiv:2612.25200v1 Announce Type: new
Abstract: Text editors typically model their text as an array of characters addressed by index. Even specialized text-editor data structures, such as ropes and piece tables, have an index-based API. Programming with this data model is challenging because each character's address---its index---constantly changes.
We argue for a different data model: a text editor should assign each character an immutable ID and use that as its address. Character IDs let one treat each character as a stable entity that moves around over time, matching users' mental model. We describe how character IDs make it easier to implement annotations, diffs, and especially collaborative editing. We also provide an open-source TypeScript library, Articulated, that implements an optimized data structure for storing the list of IDs, and we show that it has practical performance on a real text-editing trace.
Our collaborative text-editing algorithm (which also works for general lists) is simpler than prior work on Operational Transformation (OT) and Conflict-free Replicated Data Types (CRDTs): it merely combines character IDs with a general-purpose collaboration technique called server reconciliation. We nonetheless show that one of its decentralized variants is equivalent to the popular RGA CRDT.
