---
interest: medium
link: https://arxiv.org/abs/2612.37892
next_step: skim
priority: medium
slack_ts: '1798263031.444999'
source: cs.DC - Distributed Computing
status: unread
title: The Overlooked Potential of Memory Sharing in Serverless Computing
---
# The Overlooked Potential of Memory Sharing in Serverless Computing
> 原文: [https://arxiv.org/abs/2612.37892](https://arxiv.org/abs/2612.37892)

arXiv:2612.37892v1 Announce Type: new
Abstract: Retaining warm containers introduces a fundamental trade-off between memory efficiency and invocation performance in serverless computing. The extensive commonality of runtimes, libraries, dependencies, and application state across containers suggests substantial potential for memory sharing. Modern operating systems already provide mechanisms for exploiting this commonality. Surprisingly, the potential of native memory sharing remains largely overlooked: serverless frameworks often treat container memory requirements as additive, implicitly assuming no sharing; meanwhile, considerable research effort has focused on specialized memory-saving mechanisms that introduce additional complexity or runtime overhead.
To understand this overlooked opportunity and its significance, this paper investigates both the sources of memory commonality in serverless workloads and the factors governing its realization as physical memory sharing. It identifies that same-function concurrency, a major contributor to warm-container memory demand, creates particularly abundant and persistent sharing opportunities. However, even among nearly identical execution environments, much of the common state can remain unshared. We find that multiple system- and runtime-level factors can independently prevent otherwise identical memory pages from being shared, and jointly addressing these factors may increase memory sharing from below 4% to above 90%. Trace-driven simulations shows that accounting for memory sharing allows the platform to keep more containers warm under the same memory budget, reducing the cold-start rate from about 10% to nearly zero.
These findings highlight the critical importance of explicitly exploiting native memory sharing in serverless resource management to improve both memory efficiency and invocation performance.
