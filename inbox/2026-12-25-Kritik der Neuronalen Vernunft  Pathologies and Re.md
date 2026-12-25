---
title: "Kritik der Neuronalen Vernunft - Pathologies and Remedies in Deep Learning for Dynamic Economic Models"
source: "econ.GN - General Economics (AI Economics)"
link: https://arxiv.org/abs/2612.39990
priority: low
status: unread
interest: medium
next_step: skim
---
# Kritik der Neuronalen Vernunft - Pathologies and Remedies in Deep Learning for Dynamic Economic Models
> 原文: [https://arxiv.org/abs/2612.39990](https://arxiv.org/abs/2612.39990)

arXiv:2612.39990v1 Announce Type: new
Abstract: We show how to check and repair solutions of simulation-based, unsupervised deep learning solvers for dynamic economic models beyond the reach of conventional methods. Because policies are defined only implicitly by equilibrium conditions, small errors in them serve as the primary evidence of accuracy; we ask how small they should be for economic conclusions to be reliable. Standard training on a model's first-order conditions can yield small Euler errors while converging to suboptimal allocations, missing occasionally binding constraints, and misplacing long-run levels. When one network solves a model across parameter values, it can also understate how outcomes respond to parameters: structural estimates are then biased, and in a robustness analysis the least accurate estimate looks the most robust. To make these solvers a robust tool, we build constraints directly into the network, train by nonlinear least squares, and apply one Newton step to the policy that also estimates the error it removes. We prove when exact first-order conditions along simulated paths suffice for optimality, show how persistent Euler errors shift long-run levels, and introduce reference-free checks that separate numerical error from model uncertainty. We demonstrate each pathology, check, and repair in a DSGE model with irreversible investment where errors can be measured against accurate benchmarks.
