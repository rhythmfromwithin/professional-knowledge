---
interest: medium
link: https://arxiv.org/abs/2612.06704
next_step: skim
priority: medium
slack_ts: '1796726421.681609'
source: cs.DC - Distributed Computing
status: unread
title: Alleviating Storage Bottlenecks in Cosmological Simulations via Science-Preserving
  Lossy Compression
---
# Alleviating Storage Bottlenecks in Cosmological Simulations via Science-Preserving Lossy Compression
> 原文: [https://arxiv.org/abs/2612.06704](https://arxiv.org/abs/2612.06704)

arXiv:2612.06704v1 Announce Type: new
Abstract: Targeting support next-generation galaxy surveys, large-scale cosmological simulations are being conducted at increasingly finer resolutions, producing massive particle datasets that strain storage and I/O systems. Prior studies exploit spatial ordering to improve position compression, but those methodologies cannot be generalized to all physical domains such as velocity. We present APZ, an error-bounded lossy compressor that adapts to cosmological particle data with multiple domains and formats. For datasets with persistent IDs, APZ exploits the ID-encoded initial lattice structure to expose multidimensional correlations and improve data locality in the ID, position, and velocity fields. For ID-free datasets, APZ reorders velocities among particles with identical reconstructed positions, exploiting their interchangeability to enhance local correlation and improve compressibility. Experiments show that APZ achieves up to 235% higher compression ratios over the evaluated baselines on different cosmological datasets. We further integrate APZ into HyperMillennium (a representative cosmological application) workflow and validate its significant storage savings with negligible impacts on end-to-end performance and downstream analysis.
