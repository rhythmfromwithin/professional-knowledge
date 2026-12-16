---
interest: medium
link: https://arxiv.org/abs/2612.17616
next_step: skim
priority: medium
slack_ts: '1797420916.827979'
source: cs.CV - Computer Vision
status: unread
title: 'TCut: Biadjacency Transpose Graphs and Degree-Based Cluster Estimation for
  Unsupervised Zero-Shot Image Segmentation'
---
# TCut: Biadjacency Transpose Graphs and Degree-Based Cluster Estimation for Unsupervised Zero-Shot Image Segmentation
> 原文: [https://arxiv.org/abs/2612.17616](https://arxiv.org/abs/2612.17616)

arXiv:2612.17616v1 Announce Type: new
Abstract: Unsupervised zero-shot image segmentation has emerged as a compelling application of pre-trained Stable Diffusion (SD) models, whose self-attention layers encode rich spatial and semantic structure. Building on this line of work, we propose TCut, a graph-based framework with two main contributions. First, we interpret anchor-to-patch similarities, computed with the Bhattacharyya distance measure, as a bipartite graph and project it onto the image patches. The resulting biadjacency transpose (BT) graph is supported by a Hellinger-geometry bound that justifies comparing patches through shared anchors. Through a thin SVD, its normalized spectral clustering, including the Laplacian eigenvalues needed for related techniques like the eigengap heuristic and Normalized Cut, can be computed from the small anchor-by-patch matrix, which substantially reduces memory and computation relative to a dense patch graph. Second, we introduce a fully analytical estimate of the number of object groups, obtained by fitting a kernel density estimate to the degree distribution of the BT graph and counting the local minima of its gradient. Compared to the classic eigengap heuristic for pre-segmentation cluster counting, our estimation method on a BT graph recovers the number of salient object clusters for COCO-Stuff-27 images about 1.65x faster with the lowest error and highest accuracy. When applied in a spectral clustering algorithm on the same images, TCut outperforms DiffCut in mask quality but remains behind state-of-the-art methods from DiffSeg and MAN-C. We analyze the causes of this gap, tracing it to a combination of similar-size regions and fragmented backgrounds.
