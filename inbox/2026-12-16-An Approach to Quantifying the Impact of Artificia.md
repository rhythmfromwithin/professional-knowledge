---
interest: medium
link: https://arxiv.org/abs/2612.23016
next_step: skim
priority: medium
slack_ts: '1797485423.721909'
source: cs.CY - Computers and Society
status: unread
title: 'An Approach to Quantifying the Impact of Artificial Intelligence on the Sciences:
  Perspectives from Biomedicine'
---
# An Approach to Quantifying the Impact of Artificial Intelligence on the Sciences: Perspectives from Biomedicine
> 原文: [https://arxiv.org/abs/2612.23016](https://arxiv.org/abs/2612.23016)

arXiv:2612.23016v1 Announce Type: new
Abstract: Machine learning (ML) is ubiquitous in biomedical science, yet prior evidence on its implementation relies almost entirely on manual systematic reviews that do not scale beyond a few hundred papers. We present a literature-scale audit using an LLM-based pipeline to screen 27,200 open-access biomedical papers from OpenAlex---11,736 classified as using ML---against failure modes from published leakage taxonomies. The pipeline incorporates a frequency-matched non-ML comparison arm, cross-model-family validation of classification labels, blind human review of a stratified validation set, and a sandboxed execution audit following every code-availability claim in the cohort to its source.
Of 2,056 papers claiming available code, 640 (31\%) still resolve, 18 release code matching the paper's methods, and exactly one builds and executes in an isolated sandbox. Even that single paper leaves its headline result unverifiable because the released code omits the producing analysis. Yet ML papers accrue 78\% more citations than matched non-ML papers after adjustment (IRR 1.78, 95\% CI 1.64--1.94), appear in venues with 3.5$\times$ the median impact factor, and suffer no citation penalty when availability claims fail audit.
A forensic deep read of 200 papers shows automated flags mark inflated claims (median reported improvement 16.5\% vs. 4.3\%, p = .0003) rather than textual evidence of leakage itself. We report this as a failure analysis of the instrument as much as a measurement of the literature: a screen built to detect one epistemic property reliably detects a different one, and only the execution-grounded tier separates them. The pipeline, prompts, and per-paper audit records are available from the authors upon request.
