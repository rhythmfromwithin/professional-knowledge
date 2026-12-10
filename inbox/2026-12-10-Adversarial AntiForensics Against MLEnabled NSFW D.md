---
interest: medium
link: https://arxiv.org/abs/2612.13806
next_step: skim
priority: low
slack_ts: '1796911588.804239'
source: cs.CR - Cryptography and Security
status: unread
title: 'Adversarial Anti-Forensics Against ML-Enabled NSFW Detection in Digital Forensic
  Triage: Poisoning and Evasion Attacks on IPED'
---
# Adversarial Anti-Forensics Against ML-Enabled NSFW Detection in Digital Forensic Triage: Poisoning and Evasion Attacks on IPED
> 原文: [https://arxiv.org/abs/2612.13806](https://arxiv.org/abs/2612.13806)

arXiv:2612.13806v1 Announce Type: new
Abstract: Automated digital forensic triage helps examiners prioritize files for review when investigations involve large volumes of data. When an image classifier fails to flag a potentially relevant image, that image may be omitted from the prioritized review queue. This study evaluated training-time label poisoning and inference-time evasion against the ResNet-50 classifier used in IPED, a digital forensic triage platform developed by the Brazilian Federal Police. The classifier is derived from Yahoo's open\_nsfw model. At the highest poisoning rate tested, recall for images labeled not safe for work (NSFW) fell from 99.9% to 81.7%. In the evasion experiment, the fast gradient sign method pushed 98.5% of initially flagged NSFW images below the review threshold while preserving high structural similarity to the originals. Projected gradient descent pushed all images in a 500-image subset below the threshold under every tested condition. These findings show how both attacks can keep potentially relevant images out of the prioritized review queue and underscore the need to evaluate classifier robustness before deployment.
