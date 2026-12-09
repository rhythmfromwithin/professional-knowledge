---
interest: medium
link: https://arxiv.org/abs/2612.06612
next_step: skim
priority: medium
slack_ts: '1796813601.431779'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: Model-Free Validation of Machine Learning Surrogate Models Using Regional Sensitivity
  Analysis
---
# Model-Free Validation of Machine Learning Surrogate Models Using Regional Sensitivity Analysis
> 原文: [https://arxiv.org/abs/2612.06612](https://arxiv.org/abs/2612.06612)

arXiv:2612.06612v1 Announce Type: new
Abstract: Machine learning surrogate models are commonly evaluated by their predictive accuracy on hold-out data or through cross-validation, using metrics such as $R^2$, RMSE, and MAE. However, these metrics do not show whether a surrogate reproduces the input-output relationships of the reference model. Sensitivity analysis could answer this question, but most global sensitivity methods need to evaluate the model itself at specially designed input samples, which is impossible when the reference exists only as a fixed set of input-output pairs. This study proposes a model-free validation approach: the sensitivity structure of the reference and of the surrogate is estimated from the same given input-output sample, without access to the internals of either model, without a special sampling design, and without fitting any additional explanatory model. As the sensitivity analysis method we use Regional Sensitivity Analysis (RSA), which works directly on input-output samples.
The proposed approach is evaluated using three benchmark functions: the Ishigami function, the Sobol' function, and the Morris function. The benchmark experiments compare four approaches: linear regression, polynomial regression, Random Forest (RF), and extreme gradient boosting (XGBoost). A second set of experiments examines selected model configurations. For the Ishigami function, we compare a RF model with two Support Vector Regression configurations. For the Sobol' and Morris functions, we compare a RF model with two XGBoost configurations. In a controlled example, surrogates with similar predictive accuracy differ clearly in how well they reproduce the regional sensitivity structure of the reference. A sample-based sensitivity comparison thus gives a model-free check that complements conventional prediction metrics.
