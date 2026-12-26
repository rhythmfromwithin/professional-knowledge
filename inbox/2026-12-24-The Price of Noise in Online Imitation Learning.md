---
interest: medium
link: https://arxiv.org/abs/2612.38141
next_step: skim
priority: medium
slack_ts: '1798263031.569769'
source: stat.ML - Machine Learning (Statistics)
status: unread
title: The Price of Noise in Online Imitation Learning
---
# The Price of Noise in Online Imitation Learning
> 原文: [https://arxiv.org/abs/2612.38141](https://arxiv.org/abs/2612.38141)

arXiv:2612.38141v1 Announce Type: new
Abstract: An expert can teach by example even if it makes mistakes. In online imitation learning, the learner attempts the task and asks the expert what to do in every situation it reaches. We let each answer come from a known corruption distribution with probability $\eta$ and ask how many episodes the learner needs to match the trajectories of the clean expert. Known guarantees grow with $H^2$ for the horizon $H$ or with the number $|\Pi|$ of candidate policies. Does the cost come from frequent mistakes or from long tasks? Up to constant factors, the optimal number of episodes for a squared Hellinger error $\varepsilon$ is $\log|\Pi|/\varepsilon$ times the price of noise $(1-\eta+\eta\min(\kappa,H/\varepsilon))/(1-\eta)^2$, where $\kappa$ bounds how much more often the noise plays an action than the candidates do. A single algorithm attains this number, in expectation and with high probability. Neither the error rate nor the horizon sets the price alone. Mistakes on actions that candidates rarely play are expensive, and the horizon matters only when such mistakes hide small differences at many steps. The main tool is a comparison inequality for stochastic policies judged on each other's trajectories. Measured in reward, the price contains $H$ instead of $H/\varepsilon$.
