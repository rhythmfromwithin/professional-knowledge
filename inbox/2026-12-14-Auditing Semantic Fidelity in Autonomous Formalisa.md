---
interest: medium
link: https://arxiv.org/abs/2612.17398
next_step: skim
priority: high
slack_ts: '1797362192.874229'
source: cs.AI - Artificial Intelligence
status: unread
title: 'Auditing Semantic Fidelity in Autonomous Formalisation: Evidence from Anthropic''s
  Lean Mechanisation of Fermat''s Last Theorem'
---
# Auditing Semantic Fidelity in Autonomous Formalisation: Evidence from Anthropic's Lean Mechanisation of Fermat's Last Theorem
> 原文: [https://arxiv.org/abs/2612.17398](https://arxiv.org/abs/2612.17398)

arXiv:2612.17398v1 Announce Type: new
Abstract: Large-scale autonomous formalisation raises an assurance question beyond proof correctness: whether intermediate formal objects represent the mathematics they are intended to capture. We present a semantic-fidelity audit of selected declarations from Anthropic's Lean formalisation of Fermat's Last Theorem. After two exploratory cases developed the protocol, we froze it and applied it prospectively to three further pilots and a fixed-seed, heuristic-stratified extension of 40 anchor declarations. The audit examines statement, assumption, definitional, bridge, and use fidelity.
All 45 cases in the frozen primary record were below severity 2. Among the 40 extension cases, 33 were N/0 and seven received historical severity 1, mostly for legibility, provenance, or interface presentation rather than established semantic mismatch. Claude reassessed ten extension cases with primary classifications withheld but semantic contracts shared; Google Gemini then reassessed the same ten with both earlier label sets withheld. At the severity-2 threshold, primary-Claude agreement was 9/10, primary-Gemini 10/10, Claude-Gemini 9/10, and all three agreed in 9/10 cases. Audit 12 was the sole threshold disagreement: the primary audit and Gemini rated an unused absolute-irreducibility premise A/1, whereas Claude rated it A/2. No workflow identified a severity-3-or-4 discrepancy.
The cross-provider reassessment reduces one organisational-independence concern but remains contract-shared and author-supervised rather than independent human replication. Gemini's treatment of historical severity-1 representation/provenance cases supports separating auxiliary legibility and provenance observations from semantic severity. This methodological case study has no independently fixed material-positive control, so we report case-level calibration rather than prevalence, sensitivity, or false-negative rates.
