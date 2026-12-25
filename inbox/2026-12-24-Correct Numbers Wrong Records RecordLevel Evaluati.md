---
interest: medium
link: https://arxiv.org/abs/2612.37887
next_step: skim
priority: medium
slack_ts: '1798176864.647209'
source: cs.CY - Computers and Society
status: unread
title: 'Correct Numbers, Wrong Records: Record-Level Evaluation of LLM Quantity Extraction'
---
# Correct Numbers, Wrong Records: Record-Level Evaluation of LLM Quantity Extraction
> 原文: [https://arxiv.org/abs/2612.37887](https://arxiv.org/abs/2612.37887)

arXiv:2612.37887v1 Announce Type: new
Abstract: Quantity extraction is usually evaluated field by field, although applications need records in which the number, its unit, its modifier, and its source mention are jointly correct. We ask whether value-level evaluation hides extraction failures that matter for developing and choosing systems. On 5,262 expert-annotated quantities from humanitarian reports, we align predictions one-to-one with reference mentions and attribute record-level errors to individual fields. For a GPT-4.1 extractor, F1 falls from 0.91 on values to 0.71 on records. Across six model and configuration cells, value and record scores order 3 of 15 pairs differently. Field-level analysis finds two systematic failures that value scores do not see: a small model overpredicts the modifier field, and a prompt rule puts the percent sign in the unit field, where the reference names the counted entity. In controlled reruns, correcting that rule raises the record F1 of GPT-4.1 from 0.60 to 0.73, and combined with a modifier constraint it raises that of GPT-4o-mini from 0.39 to 0.62, with value F1 virtually unchanged in both cases. Independent reannotation also shows that experts agree on the original event classes for only 44% of mentions, so we score what a number refers to on 15 complete reports under a revised class inventory (633 records, k = 0.85): the pipeline recovers 90% of the values but only 58% of the records with class and unit correct.
