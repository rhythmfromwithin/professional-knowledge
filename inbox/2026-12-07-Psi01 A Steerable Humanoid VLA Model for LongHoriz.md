---
interest: medium
link: https://arxiv.org/abs/2612.06431
next_step: skim
priority: medium
slack_ts: '1796813603.481079'
source: cs.RO - Robotics
status: unread
title: '${   si}_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation'
---
# ${\Psi}_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation
> 原文: [https://arxiv.org/abs/2612.06431](https://arxiv.org/abs/2612.06431)

arXiv:2612.06431v1 Announce Type: new
Abstract: Vision-language-action models predict action chunks efficiently but tend to blindly follow training trajectories when facing out-of-domain tasks. While world models generalize more robustly, their longer inference times hinder humanoid loco-manipulation, which demands real-time execution. Combining the best of both, we present $\Psi\_{0.1}$, a hybrid humanoid foundation model with unprecedented steerability that enables up to five minutes of autonomous execution on long-horizon, whole-body loco-manipulation tasks. Specifically, we first train a predictor: a time-conditioned image world model that predicts a future image to steer task execution. We then re-purpose an existing VLA model, which predicts actions from only the current observation, to also condition on a future image. It acts as a planner in action space, steering the humanoid from the current observation toward the future image. Finally, we implement a real-time execution pipeline that streams actions to a whole-body controller, enabling more diverse motions, such as kicking and bending, that are challenging for a decoupled controller. To obtain steerability, we draw on priors from the existing image generation model and further condition it on the time horizon and language instruction. In addition, we pretrain the VLA model with variable-length action chunk prediction, allowing it to better understand the dynamics between the current observation and future image. Compared with baselines, $\Psi\_{0.1}$ generalizes better, follows language instructions more reliably, and succeeds more often on long-horizon tasks. Across seven real-world tasks, our model achieves the highest overall performance, outperforming the strongest baseline by 25% in success rate in novel scenes with unseen objects and layouts, and by 43% in task progress on cross-task transitions, supporting whole-body loco-manipulation tasks lasting up to five minutes.
