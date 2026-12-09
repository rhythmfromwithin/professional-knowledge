---
interest: medium
link: https://arxiv.org/abs/2612.06368
next_step: skim
priority: low
slack_ts: '1796813604.703839'
source: cs.CR - Cryptography and Security
status: unread
title: Succinct Post-Quantum Zero-Knowledge Proofs of Floating-Point Language-Model
  Inference
---
# Succinct Post-Quantum Zero-Knowledge Proofs of Floating-Point Language-Model Inference
> 原文: [https://arxiv.org/abs/2612.06368](https://arxiv.org/abs/2612.06368)

arXiv:2612.06368v1 Announce Type: new
Abstract: Large language models are usually served through interfaces that keep their weights secret, and a user cannot check that an answer was really computed by the advertised model and not by a cheaper substitute. The provider can settle this with a zero-knowledge proof: it commits to the weights and proves that the committed model produced the answer, while the proof reveals nothing else about the weights. To be useful, the proof should cover the floating-point arithmetic actually used to serve the model, be small and fast to check, and stay sound against quantum computers. We build such a proof for bf16 inference in which every dot product is computed exactly and rounded once. Its core is a new hash-based commitment that stores thousands of tables as rows of one Reed-Solomon code and checks all their claims, and the validity of every row, with a single folding proof. We prove it sound and hiding and bound the error of every verifier challenge by 2^-128, giving nominal 128-bit classical and 64-bit quantum security; zero knowledge of the complete proof holds under an explicit masking condition. On two cores, proving GPT-2 small takes 53 minutes and 5.1 GiB of memory; the proof is 51.6 MiB and is verified in 5.7 seconds, against 846 MiB (16 times larger) and 27.9 seconds with a standard commitment whose proof grows with the square root of the data. All 897 tampering and cheating attacks we tried were rejected.
