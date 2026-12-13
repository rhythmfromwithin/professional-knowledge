---
interest: medium
link: https://arxiv.org/abs/2612.15615
next_step: skim
priority: low
slack_ts: '1797166740.879079'
source: cs.CR - Cryptography and Security
status: unread
title: 'Revisiting Backdoor Evaluation: A Joint Framework for Assessing the Stealthiness
  and Cross-Domain Transferability of Backdoor Attacks'
---
# Revisiting Backdoor Evaluation: A Joint Framework for Assessing the Stealthiness and Cross-Domain Transferability of Backdoor Attacks
> 原文: [https://arxiv.org/abs/2612.15615](https://arxiv.org/abs/2612.15615)

arXiv:2612.15615v1 Announce Type: new
Abstract: Backdoor attacks threaten deep neural networks by inducing targeted misclassifications while preserving benign performance. As defenses against such attacks advance, extensive research has focused on detection stealthiness, while recent work has moved beyond the training distribution to examine cross-domain transferability. However, existing studies typically evaluate these two dimensions in isolation and thus cannot reliably capture practical backdoor risks under natural distribution shifts, which commonly occur in real-world deployments. To address this limitation, we propose a unified three-stage framework that jointly assesses backdoor stealthiness and transferability. Specifically, it first verifies backdoor formation in the source domain, then evaluates stealthiness using diverse backdoor detectors, and finally measures cross-domain transferability on target-domain inputs with the trained model and trigger held fixed. We further introduce the Joint Stealthiness--Transferability Score (JSTS) to summarize joint performance. Our experiments across two natural distribution shifts, eight backdoor attacks, and three neural network architectures show that greater stealthiness does not necessarily imply stronger joint performance. In particular, conventional attacks can outperform some recent attacks designed for stealth. We also observe an overall negative association between source-domain stealthiness and cross-domain transferability. These findings highlight the need to reassess backdoor attacks by considering stealthiness and transferability jointly rather than in isolation.
