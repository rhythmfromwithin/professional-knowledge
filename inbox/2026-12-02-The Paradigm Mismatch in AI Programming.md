---
interest: medium
link: https://arxiv.org/abs/2612.00410
next_step: skim
priority: low
slack_ts: '1796454868.998029'
source: cs.SE - Software Engineering
status: unread
title: The Paradigm Mismatch in AI Programming
---
# The Paradigm Mismatch in AI Programming
> 原文: [https://arxiv.org/abs/2612.00410](https://arxiv.org/abs/2612.00410)

arXiv:2612.00410v1 Announce Type: new
Abstract: Large language models (LLMs) and agentic coding tools have revived the vision of synthesizing software directly from requirements. Yet large-scale industrial experiments yield systems that remain brittle and hard to evolve. We argue that many of these difficulties stem from a \emph{paradigm mismatch}. Functional requirements are often \emph{inter-object}: scenarios in which several entities collaborate. In object-oriented programming (OOP), code is \emph{intra-object}: each class specifies one entity's complete behavior across all scenarios. To generate OOP code, an LLM must split each scenario across classes, an error-prone design task whose decisions are too many and come too fast for the developer to review. Better models will make fewer errors, but they cannot skip this task, because the target paradigm, not the model, demands it. We trace how five bodies of work, each examining a different part of AI-driven development, converge on this translation challenge: the specification, the model's reasoning, the generated code, its documentation, and human review. Through an illustrative example, we identify four resulting limitations: amplified over-specification, unmanageable cross-cutting concerns, loss of comprehension, and concealed hallucinations. We conclude with directions for mitigating the mismatch.
