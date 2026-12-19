---
interest: medium
link: https://arxiv.org/abs/2612.23275
next_step: skim
priority: high
slack_ts: '1797655689.684179'
source: cs.CL - Computation and Language (NLP)
status: unread
title: 'Validate, Diagnose, Distill: Meaning-First Evaluation of LLM Text Simplification
  for Accessible Psychosocial Counselling'
---
# Validate, Diagnose, Distill: Meaning-First Evaluation of LLM Text Simplification for Accessible Psychosocial Counselling
> 原文: [https://arxiv.org/abs/2612.23275](https://arxiv.org/abs/2612.23275)

arXiv:2612.23275v1 Announce Type: new
Abstract: For readers with cognitive or language impairments, text-based psychosocial counselling is often written in inaccessibly complex German. Our mobile counselling app therefore translates counsellor messages into simplified language on demand. The scenario is critical because a simplification error can distort therapeutic meaning. We present a three-stage study (validate, diagnose, distill) of this setting and show that the simplifications that an LLM judge scores better often lose more meaning. Validate: against 1,465 human ratings, a pairwise LLM judge prompted with the domain's plain-language rules reaches the correlation of trained raters and is robust to position bias and self-preference. Diagnose: a critic-refine loop (the loop) built from this judge wins its duels. But the criterion favours simplicity over meaning preservation, and in counselling an omission may remain invisible to the reader. When we score meaning first, the verdict flips in the duels that meaning decides: the loop silently drops or dilutes twice as many of the source's core messages as a larger zero-shot model. A blind human study confirms the reversal. Distill: a 3B on-premise student model reaches meaning parity with its $\sim 40\times$ larger teacher when distilled from the meaning-preserving zero-shot outputs rather than from the loop. The teacher's remaining advantage (65:35) lies entirely in simplicity.
