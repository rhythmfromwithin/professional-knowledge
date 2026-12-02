---
interest: medium
link: https://arxiv.org/abs/2612.00242
next_step: skim
priority: high
slack_ts: '1796245952.672359'
source: cs.CL - Computation and Language (NLP)
status: unread
title: 'Natural Language Dictionaries: Learning Interpretable Decompositions of LLM
  Behavior'
---
# Natural Language Dictionaries: Learning Interpretable Decompositions of LLM Behavior
> 原文: [https://arxiv.org/abs/2612.00242](https://arxiv.org/abs/2612.00242)

arXiv:2612.00242v1 Announce Type: new
Abstract: Large language model (LLM) research often treats broad behaviors such as sycophancy as a single unit. Yet responses that share a broad behavior can reflect separate underlying behaviors. One sycophantic response may agree with the user, while another praises them. These are more than differences in wording, since the model itself represents these behaviors separately. But splitting a broad behavior by hand may miss this internal structure, and methods such as PCA and sparse autoencoders (SAEs) produce descriptions that often sound plausible but fail to track their directions. We propose Natural Language Dictionaries (NLD), which learns a small set of natural-language descriptions directly from examples of the behavior. Each description starts as a trainable soft prompt that the model uses to rate how strongly a response expresses it. NLD trains these prompts so that their ratings together explain how responses with the behavior differ from one another, and then finds directions in the model's activations that track and steer each one. Across social sycophancy, deception, and emotion, NLD's descriptions consistently match their directions more closely than those of PCA and SAEs. NLD dictionaries are also more selective, as steering along one entry changes its own behavior more than the others. Finally, both NLD's descriptions and its directions detect the behavior in new datasets, matching or exceeding PCA, SAEs, and expert taxonomies.
