---
interest: medium
link: https://arxiv.org/abs/2612.27242
next_step: skim
priority: low
slack_ts: '1797829399.886679'
source: cs.HC - Human-Computer Interaction
status: unread
title: 'KAN-WiFi: Benchmarking Kolmogorov-Arnold Networks for Wi-Fi CSI-Based Human
  Activity Recognition'
---
# KAN-WiFi: Benchmarking Kolmogorov-Arnold Networks for Wi-Fi CSI-Based Human Activity Recognition
> 原文: [https://arxiv.org/abs/2612.27242](https://arxiv.org/abs/2612.27242)

arXiv:2612.27242v1 Announce Type: new
Abstract: Wi-Fi channel state information (CSI) enables device-free, privacy-preserving human activity recognition (HAR). Kolmogorov-Arnold Networks (KANs) replace the fixed activations of multilayer perceptrons (MLPs) with learnable univariate functions, but the many published KAN variants have not been evaluated on Wi-Fi sensing. We present KANWiFi, a benchmark of ten KAN variants with different basis functions, trained under one pipeline on CSI amplitude from three datasets-MultiEnv (three environments), StanWiFi and our MINE lab dataset-and compared with a small and a parameter-matched MLP, a 1D CNN and a BiLSTM. Within an environment, every KAN outperforms the small MLP on MultiEnv, but on MINE lab the small MLP beats six of the ten KANs, and StanWiFi does not separate the models because accuracy saturates near 100% under its random window-level split. A parameter-matched MLP performs within the range of the KANs, the 1D CNN is the most accurate model on every dataset, and the differences among the leading KANs are within the uncertainty of a single split. A controlled ablation shows that normalization and residual design, not only the basis, determine the ranking. A recording-level split removes the StanWiFi saturation and lowers KAN accuracy by a few points, whereas on MINE lab the measured window overlap does not translate into a measurable accuracy gain. In cross-environment tests on MultiEnv all KANs remain below the majority-class rate, even with unlabeled targetenvironment normalization. Code and protocols are available at https://github.com/thai-duy-quy/KAN-WiFI.
