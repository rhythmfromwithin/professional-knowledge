---
interest: medium
link: https://arxiv.org/abs/2612.25377
next_step: skim
priority: low
slack_ts: '1797741469.524879'
source: cs.CR - Cryptography and Security
status: unread
title: Complementary Internal Responses for Input-Level Backdoor Detection in Text-to-Image
  Diffusion Models
---
# Complementary Internal Responses for Input-Level Backdoor Detection in Text-to-Image Diffusion Models
> 原文: [https://arxiv.org/abs/2612.25377](https://arxiv.org/abs/2612.25377)

arXiv:2612.25377v1 Announce Type: new
Abstract: Text-to-image (T2I) diffusion models are widely used to generate high-quality images but remain vulnerable to backdoor attacks. Attackers can inject backdoors into the text encoder, the denoising network, or both to control generated content. Existing input-level defenses use generated images or internal signals from the denoising network. However, these defenses use signals obtained after text encoding, leaving internal encoder responses unused. We observe that full-prompt embedding interpolation reveals MLP response trends across encoder layers and regional self-attention changes in the denoising network that help distinguish backdoor prompts from clean prompts. In this work, we propose Complementary Internal Responses for Input-Level Backdoor Detection (CoReDet), which interpolates full-prompt embeddings toward those of an empty prompt. CoReDet analyzes the trend of MLP activation responses across text encoder layers and measures changes in cross-attention and self-attention outputs in the denoising network at the first denoising step. We compare CoReDet with six state-of-the-art input-level defenses across nine representative backdoor attacks in T2I diffusion models. Extensive experiments show that CoReDet achieves the highest average AUROC, backdoor detection rate, and accuracy of 96.54%, 97.74%, and 88.11%, respectively. The text encoder detector also strengthens denoising-based defenses against text encoder attacks.
