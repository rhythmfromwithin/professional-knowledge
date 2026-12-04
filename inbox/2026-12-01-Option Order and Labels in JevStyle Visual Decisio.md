---
interest: medium
link: https://arxiv.org/abs/2611.37999
next_step: skim
priority: medium
slack_ts: '1796345269.681699'
source: cs.CV - Computer Vision
status: unread
title: 'Option Order and Labels in Jev-Style Visual Decisions: What Training-Free
  Debiasing Transfers from Text to Vision'
---
# Option Order and Labels in Jev-Style Visual Decisions: What Training-Free Debiasing Transfers from Text to Vision
> 原文: [https://arxiv.org/abs/2611.37999](https://arxiv.org/abs/2611.37999)

arXiv:2611.37999v1 Announce Type: new
Abstract: Jev-style decision models (typed system-1 interfaces) read a choice from one prefill and require no generation, parsing or training. On text, two training-free corrections are standard: average over cyclic rotations of the option list (L0) and divide out a label prior. We ask whether they transfer to vision-language models. We evaluate seven VLMs from four families; we measure listing-order sensitivity, label bias, sorting, and pointwise scoring. Position bias is large: reversing the list changes 3.5--36% of answers on the non-MMMU datasets and 30--45% on MMMU. Overall, L0 reduces the reversal flip in every full cell; accuracy gains are family-dependent. Pointwise scoring usually loses accuracy, which is different from the results on text, while the reduced cells agree on flips. Debiasing transfers when the bias is identifiable, not by default. Our code and data are publicly available at https://github.com/Youzhi333/Option\_Order\_Label\_Visual\_Jev.
