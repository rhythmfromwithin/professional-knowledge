---
title: "Operational Environment Boundary Testing for Infrastructure as Code"
source: "cs.SE - Software Engineering"
link: https://arxiv.org/abs/2612.40155
priority: low
status: unread
interest: medium
next_step: skim
---
# Operational Environment Boundary Testing for Infrastructure as Code
> 原文: [https://arxiv.org/abs/2612.40155](https://arxiv.org/abs/2612.40155)

arXiv:2612.40155v1 Announce Type: new
Abstract: Infrastructure as Code (IaC) automates deployment, but every artifact relies on assumptions about the target platform, network, and existing system state. Reused in another environment, an artifact may succeed in one place and fail in another, and such failures can emerge at run time. Because the environment space is large and each deployment test can be costly, exhaustive testing is impractical. Coverage and static-analysis results alone do not establish an executed passing/failing pair that narrows triage to a single changed environment field. To avoid exhausting that space, we formulate finding these pairs as a budgeted search over a tester-chosen set of environments. We call a passing/failing pair that differs in exactly one represented environment field an Operational Environment Boundary (OEB). For triage, an OEB records the changed field and its value in the failing environment. We define OEB testing as this search problem and build a container-based framework for provisioning each environment, executing the playbook, checking completion, and detecting OEBs. The compared search methods share the executor and OEB detector. We design EnvScout to expand from passing configurations toward single-field neighbors for early OEB discovery. On 13 public Ansible playbooks, we measured executions to the first OEB, capping each run's count at 100. EnvScout needed fewer executions on average than each of the five search baselines and, in a separate comparison, fewer than an adaptation of Skoll's adaptive configuration search, with sequential executions within each run. The first 300 cases in unprioritized combinatorial suites contained at most one adjacent pair. With adjacent pairs first, the recorded outcomes of the first 300 cases yielded OEBs on 4 of 13 playbooks. A discovered OEB can be used to check for the observed failing condition before deployment.
