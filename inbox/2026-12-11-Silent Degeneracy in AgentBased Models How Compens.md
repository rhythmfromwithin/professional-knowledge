---
interest: medium
link: https://arxiv.org/abs/2612.15494
next_step: skim
priority: medium
slack_ts: '1797166741.654509'
source: cs.DC - Distributed Computing
status: unread
title: 'Silent Degeneracy in Agent-Based Models: How Compensating Defects Produce
  Plausible Simulation Results'
---
# Silent Degeneracy in Agent-Based Models: How Compensating Defects Produce Plausible Simulation Results
> 原文: [https://arxiv.org/abs/2612.15494](https://arxiv.org/abs/2612.15494)

arXiv:2612.15494v1 Announce Type: new
Abstract: We introduce the term silent degeneracy to isolate and operationalize a verification failure pattern in agent-based simulation: code defects produce plausible, internally consistent, non-crashing output that is nevertheless an artifact of the implementation rather than a property of the intended model. We catalogue six instances across two generations of a firm-pricing model, demonstrating three properties of the pattern: (i) output inspection and reimplementation can fail to detect it; (ii) a seven-check diagnostic suite exposes each catalogued failure, with six checks requiring at most one additional run and ablation identifying load-bearing defects; and (iii) in a model sustained by compensating defects, repairing one defect makes output worse, so plausible output is not evidence of correctness. In the specimen models, simulated GDP is proportional to firm count and nothing else; the first model achieves this via a weight-table collapse that fixes one strategy's probability at exactly 1/3 regardless of parameters, and the second via a load-bearing profit bug whose repair collapses the population from approximately 147 firms to approximately 2. Three separate analysis attempts during the forensic investigation each initially produced a different incorrect characterization; one from-specification reconstruction normalized away defects while writing clean code. This illustrates how reimplementation can destroy evidence a verifier needs when the target is the behavior of the archived program. No claim is made about real economies; the models lack calibration, validation, and a non-trivial causal channel. The contribution is methodological: an operational definition, an auditable diagnostic checklist, and a documented ablation ladder showing how compensating defects can preserve plausible aggregate output.
