---
interest: medium
link: https://arxiv.org/abs/2612.37856
next_step: skim
priority: high
slack_ts: '1798176865.752169'
source: cs.CL - Computation and Language (NLP)
status: unread
title: Generating Data for Evidence-Grounded Scientific Question Answering
---
# Generating Data for Evidence-Grounded Scientific Question Answering
> 原文: [https://arxiv.org/abs/2612.37856](https://arxiv.org/abs/2612.37856)

arXiv:2612.37856v1 Announce Type: new
Abstract: Large Language Models may generate plausible yet unsupported scientific answers when the available evidence is incomplete or insufficient. We introduce a data generation pipeline for evidence-grounded scientific QA. The pipeline generates scientific questions, retrieves supporting passages, assigns question-level groundability for questions, and samples structured reasoning traces and answers which are subsequently filtered through consistency-based selection. Applied to a European Portuguese (pt-PT) scientific corpus, the pipeline produced 17,921 instances spanning various scientific fields. We use the resulting dataset to fine-tune AMALIA, a 9B-parameter pt-PT language model, and evaluate it on a held-out set of 300 questions. Compared with the base model, the fine-tuned version substantially improves format correctness from 0.220 to 0.997, evidence support from 0.028 to 0.767, and limit recognition from 0.347 to 0.473. However, reasoning under partial evidence remains challenging, as the model produces the expected bounded answer for only 32.6% of partially groundable questions. These findings demonstrate that synthetic, document-grounded supervision can substantially improve structured and evidence-linked scientific QA in a relatively compact model, while also highlighting the need for better handling of incomplete evidence.
