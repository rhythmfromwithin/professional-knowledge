---
interest: medium
link: https://arxiv.org/abs/2612.07035
next_step: skim
priority: low
slack_ts: '1796813606.800749'
source: econ.GN - General Economics (AI Economics)
status: unread
title: 'cuSpQCP and Diff-cuSpQCP: A CUDA Interior-Point Solver and Differentiable
  Layer for Parametric Cone Programs'
---
# cuSpQCP and Diff-cuSpQCP: A CUDA Interior-Point Solver and Differentiable Layer for Parametric Cone Programs
> 原文: [https://arxiv.org/abs/2612.07035](https://arxiv.org/abs/2612.07035)

arXiv:2612.07035v1 Announce Type: cross
Abstract: This paper presents cuSpQCP (CUDA-based Sparse Quadratic Conic Program solver), a GPU interior-point solver for the parametric quadratic cone programs that a portfolio process re-solves as its inputs change. cuSpQCP follows the strongly monotone central-path formulation, with a predictor-corrector iteration and a kappa-explicit linearized surrogate of the Josephy-Newton scalar root; one factorization serves both steps, and the central path does not depend on the starting point. The step needs fewer iterations than Clarabel's linearized step, most visibly on the second-order cone programs; the warm-start reduces iterations on the quadratic programs, where re-solves pass the acceptance screen and beat the cold solve. Equilibration, KKT assembly, cone kernels, and the factorization can stay on the device across a rebalance in both the QP and SOCP configurations; refinement is reserved for the iterations that decide the tolerance. Diff-cuSpQCP, a differentiable layer on cuSpQCP, returns the gradient of a decision loss with respect to the forecast through a separate adjoint factorization; where the cone projection is not differentiable it returns one element of the Clarke generalized Jacobian, and a degenerate active set is resolved by the minimum-norm multiplier. For this family, the step and factorization reuse make sequential re-solves and differentiation practical. On an NVIDIA RTX A6000 at 1e-7 or tighter, cuSpQCP is the fastest solver on the quadratic and second-order cone rows from 1,000 assets that reached the tolerance, and Diff-cuSpQCP is the fastest layer on both programs. Decision-focused fine-tuning indicates that the layer is usable in a live portfolio process, though not as evidence of a robust alpha.
