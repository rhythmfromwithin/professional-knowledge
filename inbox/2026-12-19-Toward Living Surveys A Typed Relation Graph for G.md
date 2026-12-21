---
interest: medium
link: https://arxiv.org/abs/2612.27329
next_step: skim
priority: high
slack_ts: '1797829403.205189'
source: cs.CL - Computation and Language (NLP)
status: unread
title: 'Toward Living Surveys: A Typed Relation Graph for Generating and Updating
  Literature Reviews'
---
# Toward Living Surveys: A Typed Relation Graph for Generating and Updating Literature Reviews
> 原文: [https://arxiv.org/abs/2612.27329](https://arxiv.org/abs/2612.27329)

arXiv:2612.27329v1 Announce Type: new
Abstract: Automatic survey generation is typically cast as multi-document summarization: each paper is compressed into a summary before writing, the relations between papers are never represented, and the survey must be regenerated from scratch whenever the literature moves. We present LiveSurvey, which represents a body of work as a typed relation graph. Its nodes are papers with their key claims, its edges are relations between papers. The graph drives the writing: its communities organize the papers into sections and subsections, its stated relations supply the comparisons between papers, and each paper is written from its own source pages. Because the representation is an explicit graph, the survey becomes \emph{living}: a new paper enters as a node, is placed in the structure through its relations, and only the affected parts are rewritten. On Bloom-Eval, LiveSurvey achieves state-of-the-art performance, with the largest gains in topic coverage, citation faithfulness, and the higher-order levels of critical analysis and creation. On ResearchQA, its generated surveys cover the most rubric items in every category, answering researchers' questions better than those of prior systems. Updating a survey with a new paper takes about 4\% of the model tokens and a quarter of the time of regenerating it, and its quality stays close to that of a regeneration over many sequential updates.
