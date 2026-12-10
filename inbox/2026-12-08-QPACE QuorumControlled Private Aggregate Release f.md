---
interest: medium
link: https://arxiv.org/abs/2612.08231
next_step: skim
priority: low
slack_ts: '1796911582.170579'
source: cs.CR - Cryptography and Security
status: unread
title: 'Q-PACE: Quorum-Controlled Private Aggregate Release for Decentralized IoT
  Data Processing'
---
# Q-PACE: Quorum-Controlled Private Aggregate Release for Decentralized IoT Data Processing
> 原文: [https://arxiv.org/abs/2612.08231](https://arxiv.org/abs/2612.08231)

arXiv:2612.08231v1 Announce Type: new
Abstract: Distributed Internet of Things (IoT) deployments increasingly require cross-domain analytics without transferring sensitive streams to a common administrative authority. Existing privacy-preserving aggregation mechanisms protect individual inputs, but deployment under intermittent connectivity introduces a second challenge: the same logical query may be retried across different aggregation committees, creating opportunities for unintended additional disclosures. This paper proposes Q-PACE, a quorum-controlled private aggregate release framework that couples bounded local feature extraction, additive secret sharing, distributed noise injection, and a replicated privacy expenditure ledger. Rather than treating retry and privacy accounting as independent functions, Q-PACE binds each attempted release to a unique query identifier, a predetermined participant roster, and an explicit privacy reservation. A conservative Gaussian-based accounting analysis is developed for fixed-roster device-level replacement adjacency, including integer-valued contributions and modular reconstruction. The design separates confidentiality of intermediate contributions from privacy of released statistics and defines failure semantics that prevent a retry from silently reusing an exhausted budget. The evaluation framework combines wearable activity statistics, synthetic deployment configurations, analytical privacy-utility curves, and numerical performance scenarios. Together, these characterize the interplay among release availability, communication overhead, and cumulative disclosure in decentralized IoT analytics.
