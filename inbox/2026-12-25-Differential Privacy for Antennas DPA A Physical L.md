---
interest: medium
link: https://arxiv.org/abs/2612.39922
next_step: skim
priority: low
slack_ts: '1798263036.319089'
source: cs.CR - Cryptography and Security
status: unread
title: 'Differential Privacy for Antennas (DPA): A Physical Layer Privacy Metric for
  Secure Communication'
---
# Differential Privacy for Antennas (DPA): A Physical Layer Privacy Metric for Secure Communication
> 原文: [https://arxiv.org/abs/2612.39922](https://arxiv.org/abs/2612.39922)

arXiv:2612.39922v1 Announce Type: new
Abstract: Physical layer security (PLS) exploits the characteristics of wireless propagation and antennas to provide security at the waveform level. This work addresses transmitted symbol privacy, namely an eavesdropper's ability to distinguish between transmitted symbols. Existing PLS techniques are assessed via metrics such as bit error rate (BER), secrecy capacity, mutual information leakage, and physical layer randomness (PLR). While these characterize reliability, secrecy, leakage and statistical randomness, they do not quantify symbol distinguishability at an eavesdropper. Differential privacy (DP) provides measurable privacy guarantees by limiting how much an observer can infer about an input from its output, and has been successfully used in statistical data release and machine learning. We therefore introduce DP as a novel privacy metric for directional modulation (DM) based PLS systems. Modeling the eavesdropper channel as a binary symmetric channel (BSC), we derive a closed-form relationship between the privacy budget and eavesdropper BER and study its analytical properties. Perfect differential privacy is achieved if and only if BER equals 0.5, challenging the common practice of reading a high eavesdropper BER as strong security without considering its proximity to 0.5. To bridge theoretical privacy with practical cryptographic security, physical layer randomness is further employed to derive DP bounds. Results based on NIST statistical randomness testing (STS) show that only BER values in the interval [0.49, 0.51] satisfy all randomness requirements, yielding an equivalent DP budget, i.e., an eavesdropper advantage of 1% over random guessing, or a normalized worst-case distinguishability of 2% from Eve's perspective. Finally, simulation and experimental results suggest that several high BER DM techniques reported in the literature correspond to weaker privacy guarantees.
