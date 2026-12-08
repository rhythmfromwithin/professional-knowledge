---
interest: medium
link: https://arxiv.org/abs/2612.08022
next_step: skim
priority: medium
slack_ts: '1796726433.291629'
source: cs.CV - Computer Vision
status: unread
title: Decoupled Semantic Transport and Canonical Evidence Consensus for Training-Free
  Open-Vocabulary Segmentation
---
# Decoupled Semantic Transport and Canonical Evidence Consensus for Training-Free Open-Vocabulary Segmentation
> 原文: [https://arxiv.org/abs/2612.08022](https://arxiv.org/abs/2612.08022)

arXiv:2612.08022v1 Announce Type: new
Abstract: Open-vocabulary semantic segmentation requires a model to assign dense labels from a vocabulary that can be specified after pretraining. Although CLIP supplies a transferable image--text embedding space, its token-level evidence is not explicitly optimized for dense, boundary-sensitive recognition. We revisit this mismatch under a strict training-free constraint and formulate TG-CLIP as a semantic--geometry decoupled inference procedure with two deliberately separated operators. The first, text-bank barycentric refinement, projects each local visual token onto a soft barycentric mixture of the available class descriptors and uses that mixture as a norm-preserving residual correction. The second, canonical evidence consensus, evaluates the frozen encoder at a small set of patch-grid-compatible resolutions and mirrored views, maps all logits back to one coordinate system, and averages the aligned evidence before decoding. The resulting construction is deliberately external to the CLIP computation graph: it neither rewrites self-attention nor imports a second visual backbone, and every transformation is deterministic once the text vocabulary is fixed. We do not claim novelty for soft assignments, residual normalization, or test-time augmentation in isolation; the methodological contribution is their semantic--geometric factorization and canonical ordering. Under the evaluation protocol reported in the source study, TG-CLIP reaches 45.5 average mIoU over eight benchmarks, versus 40.1 for ProxyCLIP. The improvement is supported by the reported ablations, in which consensus inference raises the mean score from 43.9 to 45.1 and barycentric refinement further increases it to 45.5.
