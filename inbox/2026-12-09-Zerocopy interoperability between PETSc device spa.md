---
interest: medium
link: https://arxiv.org/abs/2612.11728
next_step: skim
priority: medium
slack_ts: '1797000105.936219'
source: cs.DC - Distributed Computing
status: unread
title: Zero-copy interoperability between PETSc device sparse operators and PyTorch
  autograd
---
# Zero-copy interoperability between PETSc device sparse operators and PyTorch autograd
> 原文: [https://arxiv.org/abs/2612.11728](https://arxiv.org/abs/2612.11728)

arXiv:2612.11728v1 Announce Type: new
Abstract: Unstructured sparsity is central both to scientific computing and to a growing class of deep-learning models, but the two ecosystems keep their sparse operators separate. We describe a bridge that exposes a PETSc device sparse matrix as a differentiable PyTorch operator: the matrix never leaves PETSc, only the vector operands cross the boundary via DLPack pointers. The forward pass is \code{MatMult}, the backward pass is \code{MatMultTranspose}, and both write directly into memory that PyTorch owns. On an NVIDIA A100 the bridged operator matches the speed of PETSc called directly --- $139.2$ versus $139.3\,\mu$s for a one-million-unknown block-sparse product --- and is $2.2$ times faster than \code{torch.sparse} BSR at block size 3. Reaching that performance required one non-obvious step: the zero-copy handoff itself is free, but constructing the wrapper objects costs about as much as a small sparse matrix-vector product, and the wrappers must be cached. We report correctness gates (\code{gradcheck} in double precision on the GPU and a bit-level comparison against the underlying kernel), the stream-ordering semantics that make the handoff safe, and a measurement of where the remaining cost lies. One intended gate could not be written: PETSc's device transposed product is not bit-reproducible between launches, so the backward direction is gated at $10^{-14}$ relative rather than at bit equality.
