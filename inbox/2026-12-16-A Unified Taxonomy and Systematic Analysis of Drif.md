---
interest: medium
link: https://arxiv.org/abs/2612.23108
next_step: skim
priority: medium
slack_ts: '1797485422.686029'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: A Unified Taxonomy and Systematic Analysis of Drift Detection Tools
---
# A Unified Taxonomy and Systematic Analysis of Drift Detection Tools
> 原文: [https://arxiv.org/abs/2612.23108](https://arxiv.org/abs/2612.23108)

arXiv:2612.23108v1 Announce Type: new
Abstract: Machine learning models can lose accuracy in production when incoming data differs from training data. Although many open-source tools detect such drift, they often use inconsistent terminology and implement different methods. This paper proposes a multidimensional taxonomy of drift detection methods covering detection targets (covariate drift $P(X)$, prior drift $P(y)$, and concept drift $P(y \mid X)$), monitoring requirements, algorithmic families, data compatibility, and execution characteristics.
We apply the taxonomy to seven open-source tools: River, Frouros, Alibi Detect, Evidently, NannyML, Deepchecks, and popmon, mapping 105 detectors across 59 distinct methods. We also examine their interfaces, integration options, licensing, and maintenance. Our analysis reveals that methods sharing the same name may differ in dimensionality, normalisation, and decision rules, making drift verdicts dependent on the monitored signal, configuration, and tool version.
Results show uneven coverage, with most detectors focusing on label-agnostic, univariate batch tests for covariate drift. Detector counts alone do not indicate practical suitability, as reporting, integration, licensing, and maintenance vary substantially. The proposed taxonomy and detector inventory support informed tool selection, consistent terminology, and reproducible evaluation of drift detection methods.
