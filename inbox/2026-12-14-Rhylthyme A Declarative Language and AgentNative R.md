---
interest: medium
link: https://arxiv.org/abs/2612.17412
next_step: skim
priority: medium
slack_ts: '1797362198.896319'
source: cs.DC - Distributed Computing
status: unread
title: 'Rhylthyme: A Declarative Language and Agent-Native Runtime for Human-Executed,
  Resource-Constrained Schedules'
---
# Rhylthyme: A Declarative Language and Agent-Native Runtime for Human-Executed, Resource-Constrained Schedules
> 原文: [https://arxiv.org/abs/2612.17412](https://arxiv.org/abs/2612.17412)

arXiv:2612.17412v1 Announce Type: new
Abstract: Scheduling software falls into three kinds: tools that compute a plan and hand it to a person as a static artifact; engines that execute a dependency graph on machines with no person in the loop; and checklists with timers that walk a person through steps without any model of shared resources or parallel work. Rhylthyme ("real time") is built for what falls between them: capacity-constrained, multi-track schedules whose executor is a human working against a clock, with steps the executor starts and ends. We describe (i) a compact JSON language of parallel tracks, timed steps, dependency triggers, environments and resource constraints, annotated with workflow and time ontology terms; (ii) a validator, an auto-planner with several strategies, and two runtimes (a terminal runner and a web player with timeline, itinerary and dependency-graph views); and (iii) a Model Context Protocol server that exposes validation, timing analysis, catalog search, import and publication as annotated tools, so that a language-model agent authors and delivers a schedule as tool calls, not prose. On 24 expert-authored programs, a four-turn authoring prompt improves step and dependency extraction on all seven models tested, from six vendors, and raises the number that validate and match the expert's makespan and critical chain from at most 4 to between 9 and 16 on the four models that ran the full set; the prompt matters more than the model. We position the system against project scheduling, air-traffic flow management, temporal constraint networks, robot task scheduling, kitchen and laboratory schedulers, and workflow engines, arguing that its contribution is a narrow one: capacity constraints and cross-track dependencies inside a followable, human-executed timeline, one schema used across domains, and an agent interface whose validator refuses malformed programs before they are published.
