---
interest: medium
link: https://arxiv.org/abs/2612.15610
next_step: skim
priority: high
slack_ts: '1797166741.508509'
source: cs.LG - Machine Learning
status: unread
title: 'SafeDecontam: Risk-Controlled Benchmark Decontamination'
---
# SafeDecontam: Risk-Controlled Benchmark Decontamination
> 原文: [https://arxiv.org/abs/2612.15610](https://arxiv.org/abs/2612.15610)

arXiv:2612.15610v1 Announce Type: new
Abstract: Benchmark corpus filtering requires an explicit operating point: permissive rules leave leakage in place, whereas aggressive rules delete legitimate related material. SafeDecontam is a source-level deletion rule applied after an upstream retriever returns candidate documents for known benchmark items. Its evidence adapter combines lexical similarity, constraint agreement, answer support, chronology, and page-level pooling; the scorer is fixed before calibration. For each source item, calibration applies an exact one-sided tolerance procedure to the largest score among retain-labeled candidates, and the method abstains when the clean calibration reservoir cannot support the requested collateral-deletion budget. We evaluate SafeDecontam on constructed pairs from public benchmark artifacts and on raw web-search evidence; in a blinded and adjudicated Massive Multitask Language Understanding (MMLU) audit, it achieves 81.71 percent recall, 100 percent precision, and 0.9894 area under the receiver operating characteristic curve (AUROC), with no clean removals among 71 items (one-sided 95 percent exact upper bound 4.13 percent). Recall drops on external benchmark families and a cross-lingual probe, so evidence coverage and calibration data must be established for each family. SafeDecontam is thus a corpus-deletion policy for retrieved candidates with an explicit damage budget and abstention condition; it does not establish model training exposure or score inflation.
