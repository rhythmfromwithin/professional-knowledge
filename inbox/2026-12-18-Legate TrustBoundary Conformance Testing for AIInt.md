---
interest: medium
link: https://arxiv.org/abs/2612.25269
next_step: skim
priority: low
slack_ts: '1797741471.953889'
source: cs.SE - Software Engineering
status: unread
title: 'Legate: Trust-Boundary Conformance Testing for AI-Integrated Software'
---
# Legate: Trust-Boundary Conformance Testing for AI-Integrated Software
> 原文: [https://arxiv.org/abs/2612.25269](https://arxiv.org/abs/2612.25269)

arXiv:2612.25269v1 Announce Type: new
Abstract: AI is being integrated into high-stakes, citizen-facing software faster than it can be assured, and the governments regulating it write policy they can neither implement nor verify at scale. We present Legate, an expert-driven, report-only harness that assesses an AI-integrated system -- from a single model call to an autonomous agent -- by reconstructing it as a trust-boundary graph and certifying that graph against policy. Legate has five layers. It identifies the security boundaries where untrusted content or privileged authority crosses into the system; compiles them into a directed trust-boundary graph, derived from design and/or code by a coding agent, with reflexion analysis and severity-ranked unknowns for under-specified components; translates controls from OWASP (the LLM and Agentic Top 10) and NIST (the AI RMF) into machine-checkable predicates over the graph; orchestrates existing tools -- garak, promptfoo, AgentDojo, static scanners -- as witnesses for those predicates rather than reimplementing them; and emits a conformance attestation explicit about coverage, so under-specified parts lower a coverage score and are never silently passed. We give a formal model and prove the attestation is sound -- it never issues a passing verdict that conceals an unassessed boundary -- that its severity ranking is monotone in the authority a blind spot gates, and that monitor placement admits a (1-1/e) approximation via submodular maximization. We specify a benchmark (graph fidelity, detection, orchestration lift, and coverage honesty under partial input) against single-tool baselines, demonstrate the pipeline on a government citizen-services assistant, and report a first measured instantiation of the detection claim across five model families that grounds the model transmission probability in real compliance data. The full benchmark study is forthcoming.
