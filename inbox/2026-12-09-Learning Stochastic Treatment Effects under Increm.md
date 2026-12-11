---
interest: medium
link: https://arxiv.org/abs/2612.11848
next_step: skim
priority: medium
slack_ts: '1797000098.721439'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: Learning Stochastic Treatment Effects under Incremental Propensity Score Intervention
---
# Learning Stochastic Treatment Effects under Incremental Propensity Score Intervention
> 原文: [https://arxiv.org/abs/2612.11848](https://arxiv.org/abs/2612.11848)

arXiv:2612.11848v1 Announce Type: new
Abstract: Stochastic interventions provide a flexible framework for causal effect estimation when deterministic treatment assignment is infeasible or scientifically undesirable. In many medical and policy applications, interventions seek to modify the probability of treatment rather than assign a uniform treatment decision. This paper studies incremental propensity score interventions, which multiplicatively shift the odds of treatment while preserving the stochastic nature of the observational policy. We formalize two policy-relative estimands: the Stochastic Average Treatment Effect (SATE), which quantifies the population-level change in expected outcomes under an incremental stochastic policy relative to the observed policy, and the Stochastic Conditional Average Treatment Effect (SCATE), which characterizes heterogeneous effects across covariate profiles. When the propensity score is known, we derive an efficient influence function (EIF)-based SATE estimator that corrects outcome regression error through residual adjustment. When the propensity score is unknown, we introduce a representation-learning framework that decomposes the covariates into three role-specific components, allowing more reliable estimation of the nuisance functions for the SATE estimation. For SCATE, we construct an EIF-based pseudo-outcome whose conditional expectation equals the target effect and estimate this conditional expectation through cross-fitted regression. Extensive experiments on simulated and real-world data demonstrate that the proposed framework improves both SATE and SCATE estimation task under incremental propensity score interventions.
