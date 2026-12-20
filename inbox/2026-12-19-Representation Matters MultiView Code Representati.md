---
interest: medium
link: https://arxiv.org/abs/2612.27236
next_step: skim
priority: low
slack_ts: '1797741482.732059'
source: cs.SE - Software Engineering
status: unread
title: 'Representation Matters: Multi-View Code Representations for More Effective
  AI-Assisted Refactoring Detection'
---
# Representation Matters: Multi-View Code Representations for More Effective AI-Assisted Refactoring Detection
> 原文: [https://arxiv.org/abs/2612.27236](https://arxiv.org/abs/2612.27236)

arXiv:2612.27236v1 Announce Type: new
Abstract: Prior studies represent source code either as token sequences, which capture lexical cues, or as syntactic structures, which make hierarchy explicit, and multi-view approaches tie the representation to the model design. This paper asks whether enriching the code representation alone, with the model unchanged, improves refactoring detection. The hypothesis is that combining sequential and structural views yields more precise and stable detection than either single view. In a controlled experiment, a Transformer encoder and a graph neural network are trained independently, their embeddings are frozen, and a lightweight classifier uses their concatenation. The dataset contains 6,000 Python function pairs drawn from 24 open-source repositories, with labels validated by experts on a sample, and evaluation uses ten-fold cross-validation grouped by commit. The multi-view representation significantly outperforms both single-view baselines across all folds, mainly by reducing false positives. These findings suggest that representation enrichment offers a practical, model-agnostic direction for code intelligence tools, to be extended to other programming languages and tasks.
