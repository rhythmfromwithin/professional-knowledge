---
interest: medium
link: https://arxiv.org/abs/2612.06664
next_step: skim
priority: medium
slack_ts: '1796813605.224209'
source: cs.DC - Distributed Computing
status: unread
title: 'The Rank-Provenance Gap: Silent Remapping and Its Cost in Distributed LLM
  Training'
---
# The Rank-Provenance Gap: Silent Remapping and Its Cost in Distributed LLM Training
> 原文: [https://arxiv.org/abs/2612.06664](https://arxiv.org/abs/2612.06664)

arXiv:2612.06664v1 Announce Type: new
Abstract: Topology-aware placement assumes that each worker receives the rank the operator intended. In practice the final rank comes from whichever layer of the launch stack assigns it last, and that layer can replace an explicit placement while the launch still succeeds. This technical report is a measurement study of that rank-provenance gap. It combines a source audit of 16 rank-producing launch paths, controlled launches, and fixed-allocation timing on two accelerator platforms; it reports no new placement algorithm. On a four-node A800 allocation, the PyTorch 2.11 torchrun c10d backend replaced all four explicitly requested node ranks with their positions in a name-sorted participant list and exited normally, with no diagnostic; the documentation ties the option to the static backend, which delivered the ranks unchanged, and later releases warn. In an Ascend 910C post-training stack, the verl Ray controller numbered workers by sorting host IP addresses as text. On a 128-die, two-chassis allocation with the node set and weight-refit configuration fixed, a chassis-contiguous order reduced steady-state step time from 178.65 to 156.70 seconds (12.3%) relative to this historical default. A uniform order with the same number of chassis crossings as the default was 17.46 seconds per step faster than the default, so the crossing count alone does not determine the cost. On three further chassis pairs, fully interleaving the ranks lowered large-message AllGather bandwidth from 97.9-100.5 to 47.5-54.8 GB/s. Within one chassis, tested reorderings changed actor-update time by less than 2%, and differences between selected A800/InfiniBand orders were comparable to repeat variation. A startup check that compares the delivered worker map with a declared host manifest lets operators find such a mismatch before attributing a slowdown to the network or changing the placement.
