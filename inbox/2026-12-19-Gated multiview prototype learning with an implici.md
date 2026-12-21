---
interest: medium
link: https://arxiv.org/abs/2612.27307
next_step: skim
priority: high
slack_ts: '1797829397.963469'
source: cs.LG - Machine Learning
status: unread
title: Gated multi-view prototype learning with an implicit graph representation for
  seizure onset zone localization
---
# Gated multi-view prototype learning with an implicit graph representation for seizure onset zone localization
> 原文: [https://arxiv.org/abs/2612.27307](https://arxiv.org/abs/2612.27307)

arXiv:2612.27307v1 Announce Type: new
Abstract: Intracranial EEG recordings vary across patients and recording sites, making it difficult to identify which signal patterns support seizure onset zone localization. We present SMANet, a model that combines raw waveforms and Morlet time-frequency features to assign each recording window to four banks of eight learned prototypes. A signal-dependent gate weights the contribution of each bank. We show that these weighted affinities define a bipartite graph between windows and prototypes. The overlap between the gate weights bounds the similarity of two windows. The resulting window and channel kernels are positive semidefinite with rank at most 32, so channel similarities can be computed without constructing a full window similarity matrix. On an internal patient-disjoint split of Omni-iEEG, channel localization yielded an area under the receiver operating characteristic curve (AUROC) of 0.855 for SMANet and 0.740 for a raw waveform baseline. The corresponding areas under the precision-recall curve were 0.460 and 0.300. Across the three sources with channel labels, the AUROC differences ranged from 0.115 to 0.120. A separate outcome head conditioned on the recorded resection yielded an AUROC of 0.775 for Engel class I. These single-run results describe discrimination within the study cohort. The graph formulation identifies how prototype selection constrains similarity across recordings.
