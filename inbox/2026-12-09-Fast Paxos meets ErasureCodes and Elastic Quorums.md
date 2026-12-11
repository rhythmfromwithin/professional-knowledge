---
interest: medium
link: https://arxiv.org/abs/2612.12481
next_step: skim
priority: medium
slack_ts: '1797000095.235769'
source: cs.DC - Distributed Computing
status: unread
title: Fast Paxos meets Erasure-Codes and Elastic Quorums
---
# Fast Paxos meets Erasure-Codes and Elastic Quorums
> 原文: [https://arxiv.org/abs/2612.12481](https://arxiv.org/abs/2612.12481)

arXiv:2612.12481v1 Announce Type: new
Abstract: Erasure coding can substantially reduce the bandwidth and storage costs of distributed consensus, and dual-path protocols are a particularly natural fit for it. In such protocols, a fast one-round-trip path operates under favorable conditions while a classic multi-round path provides a safety net under contention or failure. We present Fast-eAID, the first crash-fault-tolerant consensus protocol that brings erasure-coded dispersal and elastic quorums to the dual-path setting. Built on Fast Paxos, Fast-eAID commits in a single round trip on the fast path, with clients proposing directly to acceptors, and falls back to a leader-driven classic path under contention or failure. By incorporating eAID, an asynchronous dispersal scheme, Fast-eAID enables seamless switching between the two paths without re-encoding. The principal technical contributions are two-fold. First, elastic quorum selection lets every proposer independently choose its quorum size per proposal, trading per-acceptor data volume against the number of responses it must await, with no metadata overhead. Second, elastic quorums require a substantive change at the heart of consensus safety. Fast-eAID introduces a safe-adoption criterion that governs when a leader may adopt or override a coded value whose fragments may be dispersed across rounds with differing quorum sizes. We prove its correctness and establish the underlying algorithmic foundations. We evaluate Fast-eAID analytically, deriving the communication, storage, and latency costs of each path against Classic and Fast Paxos, and via Monte Carlo simulation under a geo-distributed network model. In a cluster of 11 acceptors tolerating 5 failures, Fast-eAID commits at the same latency as Fast Paxos while incurring one third of the communication cost, or one fifth when a proposer widens its quorum to the full cluster.
