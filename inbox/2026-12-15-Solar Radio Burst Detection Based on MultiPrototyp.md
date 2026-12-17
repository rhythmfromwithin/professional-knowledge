---
interest: medium
link: https://arxiv.org/abs/2612.19127
next_step: skim
priority: medium
slack_ts: '1797485420.521209'
source: cs.CV - Computer Vision
status: unread
title: Solar Radio Burst Detection Based on Multi-Prototype Guided Semi-Supervised
  DETR
---
# Solar Radio Burst Detection Based on Multi-Prototype Guided Semi-Supervised DETR
> 原文: [https://arxiv.org/abs/2612.19127](https://arxiv.org/abs/2612.19127)

arXiv:2612.19127v1 Announce Type: new
Abstract: Real-time detection of solar radio bursts (SRBs) is essential for solar physics research and space weather warning. Labeling spectra from solar radio spectrometers requires domain expertise in astronomy, as burst events exhibit large scale variations, weak signatures, complex noise, and a long-tailed distribution. Current fully supervised models require extensive manual annotation. Semi-supervised models require only limited annotations and are more suitable for this application. But existing semi-supervised object detection (SSOD) frameworks for SRB detection still exhibit insufficient detection accuracy and unstable training.In this paper, we propose a multi-prototype-guided SSOD transformer for SRB detection (Multi-Prototype Guided Semi-Supervised Detection Transformer for Solar Radio Burst, MGSDETR4SRB). It aims to reduce label dependence through multi-dimensional prototype-guided pseudo-label filtering, improving supervision for tail classes and low-quality samples. We design structure-guided prototype consistency learning and uncertainty-based consistency learning, suppress noise propagation, and enhance the recognition accuracy of weak-signal bursts and multi-scale bursts. The model exhibits stable training and achieves high-precision detection of Type II, Type III, Type III s, Type IV, and Type V bursts. Experimental results show that the $mAP\_{50}$ of the proposed model reaches 87.9\%, and the recall increases from 83.3\% to 91.7\%. In particular, the detection performance is significantly improved for the tail class Type IV as well as for Type III and Type III s bursts, which are easily confused with noise. The proposed method achieves high-precision SRB detection, providing a useful reference for other astronomical information processing tasks with limited annotated data.
