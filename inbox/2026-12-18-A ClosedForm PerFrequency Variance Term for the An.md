---
interest: medium
link: https://arxiv.org/abs/2612.25401
next_step: skim
priority: high
slack_ts: '1797655695.985439'
source: cs.LG - Machine Learning
status: unread
title: A Closed-Form Per-Frequency Variance Term for the Ancestral Sampler of Blurring
  Diffusion
---
# A Closed-Form Per-Frequency Variance Term for the Ancestral Sampler of Blurring Diffusion
> 原文: [https://arxiv.org/abs/2612.25401](https://arxiv.org/abs/2612.25401)

arXiv:2612.25401v1 Announce Type: new
Abstract: The ancestral sampler of a diffusion model draws each reverse step from the posterior of the forward process, with the network's estimate in the place of the clean image. Even with the exact denoiser, this step has the right mean and too little variance. By the law of total variance it drops the uncertainty that remains about the clean image, and the loss adds up when the steps are few. Existing corrections obtain that uncertainty from the network with extra training or extra evaluations. They do not cover blurring diffusion, whose forward process treats each frequency differently. We show that for blurring diffusion the dropped variance has a closed form per frequency when the data are modelled as independent Gaussian frequencies with the measured spectrum. Adding this term makes every step draw from the exact reverse transition of that model with the exact denoiser. A chain that starts from the forward marginal then keeps it for any number of steps and any time grid. The term costs no extra network evaluation, no training and no tuned parameter. For any data, the term is an upper bound of the average dropped variance of each frequency.
