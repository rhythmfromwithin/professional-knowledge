---
interest: medium
link: https://arxiv.org/abs/2612.02534
next_step: skim
priority: medium
slack_ts: '1796540434.758469'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: Queueing-Aware Learning for Multi-Price Dynamic Pricing
---
# Queueing-Aware Learning for Multi-Price Dynamic Pricing
> 原文: [https://arxiv.org/abs/2612.02534](https://arxiv.org/abs/2612.02534)

arXiv:2612.02534v1 Announce Type: new
Abstract: Many data-driven control problems in stochastic systems involve large policy classes, state-dependent transition dynamics, and observations generated endogenously by past controls. We show how structural knowledge of the underlying model can convert these difficulties into statistical advantages. We study online learning of congestion-dependent pricing policies in a service system where customers respond nonparametrically to both price and delay. Rather than learning each pricing policy separately or estimating every arrival rate uniformly well, our approach learns the shared arrival rates from observations pooled across policies and directs estimation accuracy toward the states that matter for stationary performance. The key point is an alignment induced by the birth-death structure of the queueing model: the resulting error in the estimated objective and the expected visitation frequencies of each state are both tied to the same stationary probabilities. We instantiate this principle in QALIF, a queueing-structured online learning method based on cross-policy data pooling and properly designed upper confidence bounds. QALIF achieves $O(\sqrt{LT}\log(LT))$ regret over $T$ regenerative cycles, together with an $\Omega(\sqrt{LT})$ minimax lower bound. More broadly, the sensitivity and concentration tools developed here illustrate how birth-death structure can guide the design and analysis of data-driven methods beyond the dynamic pricing setting.
