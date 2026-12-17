---
interest: medium
link: https://arxiv.org/abs/2612.19125
next_step: skim
priority: medium
slack_ts: '1797485421.431689'
source: cs.CV - Computer Vision
status: unread
title: 'UC-DiffuMambaNet: a diffusion-aware Mamba--attention network for Mayo endoscopic
  severity grading in ulcerative colitis'
---
# UC-DiffuMambaNet: a diffusion-aware Mamba--attention network for Mayo endoscopic severity grading in ulcerative colitis
> 原文: [https://arxiv.org/abs/2612.19125](https://arxiv.org/abs/2612.19125)

arXiv:2612.19125v1 Announce Type: new
Abstract: Reliable Mayo endoscopic severity grading is important for treatment selection and mucosal-healing assessment in ulcerative colitis (UC). However, automated grading is difficult because inflammatory signs are fine-grained, spatially diffuse, and ordinal. We propose a diffusion-aware Mamba-attention network for UC severity grading, called UC-DiffuMambaNet. UC-DiffuMambaNet contains three novel modules: (1) the Severity Mamba Mixer (SMM), which first enhances lesion-relevant tokens. It then uses dual-time-constant selective state-space modeling to preserve local lesion texture and carry attenuated inflammatory evidence across weak or discontinuous mucosal regions; (2) the Medical Window Attention (MWA), which further combines local window details with cross-window context from representative tokens, using a lesion-aware gate to balance local and global cues; and (3) the Auxiliary Hierarchical Classification Head (AHCH), which provides auxiliary coarse-to-fine ordinal regularization. On a private clinical dataset (Dataset A) and the public LIMUC dataset (Dataset B), UC-DiffuMambaNet achieved ACC/QWK/F1 scores of 91.49\%/96.39\%/90.93\% and 80.01\%/87.60\%/74.19\%, respectively. Ablation studies showed that SMM provided the largest single-module gain. SWA improved robustness on heterogeneous public images, and the hierarchical head served as an auxiliary ordinal constraint in the full model. This framework demonstrates potential as a computer-aided tool for endoscopic grading, assisting clinicians in more efficient and consistent UC severity assessment.
