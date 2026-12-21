---
interest: medium
link: https://arxiv.org/abs/2612.27492
next_step: skim
priority: low
slack_ts: '1797829394.788939'
source: cs.CR - Cryptography and Security
status: unread
title: Algorithmic Stability of LTL Safety Specification Mining for LLM Agent Runtime
  Monitors
---
# Algorithmic Stability of LTL Safety Specification Mining for LLM Agent Runtime Monitors
> 原文: [https://arxiv.org/abs/2612.27492](https://arxiv.org/abs/2612.27492)

arXiv:2612.27492v1 Announce Type: new
Abstract: Passive mining of Linear Temporal Logic (LTL) invariants from benign agent trajectories is the prevailing paradigm for constructing runtime safety monitors in LLM agent systems. This paradigm is known to leave large fractions of injection attacks undetected, but the cause of this coverage gap has not been formally characterized: is it algorithmic instability (the mined specification changes with small perturbations to training data) or distributional shift (attacks use tool patterns structurally absent from the benign training distribution)? We adapt the algorithmic stability framework of Bousquet and Elisseeff (2002) to LTL specification mining over finite template families. We prove that unanimous LTL mining is beta-stable with beta <= K\_b/K, where K is the template cardinality and K\_b is the number of templates with positive benign firing probability, and that E[beta] decays exponentially with training size n. This is a distance between selected rule sets, not a loss-based uniform stability, and yields no generalization bound. Empirically on 147 AgentDojo benign trajectories and K = 8 templates, leave-one-out beta reaches 0 at n = 147, and coverage varies by only 0.003 across a 10x increase in training size. Our main empirical result is a decomposition of the coverage gap. Because every template in our family requires at least two tool calls to fire, and 59.3% of the injection attacks are shorter than that, no family of this form can exceed 40.7% injection coverage: the dominant term is a limit of the specification language, not of the mining algorithm or the benign data. Against that ceiling, unanimous mining reaches 27.3% and Consensus Mining (CMine) 45.5% on the form-reachable subset. Our template family was derived from the attacks it is evaluated on; under a held-out protocol the re-derived families detect no injections, so in-sample figures are upper bounds.
