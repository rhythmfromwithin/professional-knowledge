---
interest: medium
link: https://arxiv.org/abs/2611.38105
next_step: skim
priority: high
slack_ts: '1796245926.169559'
source: cs.AI - Artificial Intelligence
status: unread
title: 'Beyond Group Size: The Spectral Geometry of Plackett-Luce Supervision'
---
# Beyond Group Size: The Spectral Geometry of Plackett-Luce Supervision
> 原文: [https://arxiv.org/abs/2611.38105](https://arxiv.org/abs/2611.38105)

arXiv:2611.38105v1 Announce Type: new
Abstract: LLM post-training increasingly uses ranked groups of candidate responses rather than isolated pairwise choices. But a complete ranking is not simply a collection of independent pairwise comparisons: under the Plackett-Luce model, candidates are selected sequentially, so a pair contributes information only while both members remain in the ranking.
We show that the Fisher information in a complete ranking has an exact graph representation with two distinct ingredients. The first is classical pairwise discriminability: candidates with similar scores reveal more about their score difference than candidates whose ordering is nearly certain. The second is listwise exposure: even when a pair's own scores stay fixed, its contribution changes with the other candidates because they determine how long the pair remains jointly active. We derive universal bounds on this exposure and use them to relate the exact Plackett-Luce Fisher operator to a much simpler reward-gap graph. The graph's connectivity then controls the relative-score direction that the ranking identifies least well, within a factor determined by group size.
At complete symmetry, this weakest-direction information increases with group size but quickly saturates, even while ranking entropy and total Fisher information continue to grow. More generally, group size and reward range do not determine the weakest direction. Across 9,696 exact instances, our spectral bounds hold without genuine violation. In a controlled example with the same group size and reward range, weakest-direction curvature changes by a factor of 8384 while total Fisher information moves in the opposite direction; nearly trace-matched configurations can still differ by hundreds-fold. These are local information-geometric results, not finite-sample or downstream-training guarantees.
