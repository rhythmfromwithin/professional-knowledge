---
interest: medium
link: https://arxiv.org/abs/2612.19049
next_step: skim
priority: high
slack_ts: '1797485416.089059'
source: cs.CL - Computation and Language (NLP)
status: unread
title: HOJO-ASR Technical Report
---
# HOJO-ASR Technical Report
> 原文: [https://arxiv.org/abs/2612.19049](https://arxiv.org/abs/2612.19049)

arXiv:2612.19049v1 Announce Type: new
Abstract: Multilingual and multi-dialect speech recognition in real-world scenarios remain challenging due to complex acoustic conditions, frequent code-switching, and non-standard pronunciation. We present Hojo-ASR, a family of speech recognition models comprising Hojo-ASR-V1 for English-centric scenarios and HojoASR-Multi-V1 for multilingual scenarios covering 10 foreign languages and 10 Chinese dialects. Built on the Qwen3-4B large language model, Hojo-ASR adopts a Speech-Encoder + Conformer-Adapter + LLM architecture that couples fine-grained acoustic feature extraction with long-range semantic modeling. We design a six-stage modular training pipeline and introduce Group Relative Policy Optimization (GRPO) based reinforcement learning for targeted post-training, which substantially improves robustness under noisy and conversational conditions and reduces average English word-error rate from 4.89 to 4.46. For multilingual training, we incorporate multi-objective optimization (MOO) to resolve cross-lingual gradient conflicts and mitigate performance trade-offs between languages. On the Open-ASR-Leaderboard, Hojo-ASR-V1 and Hojo-ASR-Multi-V1 achieves top-tier results for English and multilingual track respectively, outperforming strong open-source baselines such as Whisper and Qwen3-ASR-1.7B while remaining lightweight and deployment-friendly. Furthermore, we extend the model with streaming decoding, language/dialect identification, and punctuation prediction. Currently the non-streaming models have been open sourced, and the streaming models with language/dialect identification will also be released soon.
