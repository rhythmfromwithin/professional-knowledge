---
interest: medium
link: https://arxiv.org/abs/2612.25608
next_step: skim
priority: medium
slack_ts: '1797741473.224229'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: 'Residual-Space Programming: Bringing LLMs into Statistical Model Revision'
---
# Residual-Space Programming: Bringing LLMs into Statistical Model Revision
> 原文: [https://arxiv.org/abs/2612.25608](https://arxiv.org/abs/2612.25608)

arXiv:2612.25608v1 Announce Type: new
Abstract: How can a large language model strengthen white-box statistical modeling without acting as a black-box predictor or surrendering formal error control? We introduce residual-space programming (RSP), which keeps every distributional model as an explicit probabilistic expression graph. One reverse-mode sweep returns the score residuals at all nodes. We use them to rank structural edits and locate latent effects before joint refitting. The deterministic search (RSP-Base) requires no language-model calls. Two blind calls in RSP-LLM enlarge the model class by proposing new features, leaving estimation and testing unchanged. Domain constraints in RSP-Rules restrict the same class. We use the node scores to estimate the gain from relaxing a constraint. A graphical test controls familywise error in model selection. To assess which edits contribute to the final fit, RSP-Certify undoes selected rewrites and refits the reduced models. Over the resulting dictionary, we give simultaneous finite-sample lower bounds on the weight an optimal predictive mixture assigns to models retaining a given structure. For each LLM studied, we identify tasks on which these bounds certify that every optimal mixture must retain LLM-proposed features.
