---
interest: medium
link: https://arxiv.org/abs/2612.23078
next_step: skim
priority: low
slack_ts: '1797569738.138399'
source: cs.CR - Cryptography and Security
status: unread
title: 'PreGuard: Pre-LLM Guardrails for Implicit Malicious Detection'
---
# PreGuard: Pre-LLM Guardrails for Implicit Malicious Detection
> 原文: [https://arxiv.org/abs/2612.23078](https://arxiv.org/abs/2612.23078)

arXiv:2612.23078v1 Announce Type: new
Abstract: Large Language Models (LLMs) have demonstrated remarkable capabilities, yet are vulnerable to generating harmful content, particularly when exposed to implicit malicious prompts that leverage seemingly innocuous terms with risk background knowledge. Existing guardrail approaches primarily focus on explicit harmful content but struggle with these implicit threats. We introduce the concept of Contextual Implicit Harmful Prompts and present ImplicitHarmBench, a novel benchmark of 10K prompts derived from 200 background events across 9 malicious categories that test guardrails' ability to detect implicit malice. Through causal analysis, we identify confounding factors in conventional guardrail approaches and propose PreGuard, a novel framework that incorporates external structured knowledge and reasoning paths as instrumental variables to overcome these limitations. PreGuard extracts entities from input prompts, retrieves associated background knowledge, and employs logical reasoning to assess potential harm. Comprehensive experiments demonstrate that PreGuard outperforms existing methods on ImplicitHarmBench while maintaining competitive performance on explicit harmful content detection. Our approach not only improves detection accuracy but also enables interpretable safety evaluations and refinement of implicit harmful prompts, establishing a robust defense for LLM applications. The code and data for PreGuard are provided in the software.
