---
interest: medium
link: https://arxiv.org/abs/2612.15817
next_step: skim
priority: medium
slack_ts: '1797166738.343989'
source: cs.RO - Robotics
status: unread
title: 'How a Small Pose Term Removes the Local Minima of Image-Based Visual Servoing:
  A Saddle-Node Analysis of Hybrid 2D/3D Control'
---
# How a Small Pose Term Removes the Local Minima of Image-Based Visual Servoing: A Saddle-Node Analysis of Hybrid 2D/3D Control
> 原文: [https://arxiv.org/abs/2612.15817](https://arxiv.org/abs/2612.15817)

arXiv:2612.15817v1 Announce Type: new
Abstract: Hybrid visual servoing laws that weight an image-point error together with a pose error are observed to avoid the local minima of image-based visual servoing (IBVS), but no analysis explains why or states how much pose weight is needed. We study the law that minimises $E\_h=\tfrac12\|\mathbf s-\mathbf s^\*\|^2+\tfrac{\rho}{2}(\|\mathbf t\|^2/\bar Z^2+\theta^2)$ by a weighted Gauss--Newton step, and show that it is a gradient flow of $E\_h$ for every $\rho>0$. We prove that every nondegenerate IBVS local minimum survives for small $\rho$, so a positive threshold is unavoidable. We then combine two equilibrium searches, which together reproduce the certified equilibrium counts of known benchmark cases, with pseudo-arclength continuation in $\rho$. In all tested geometries, each IBVS local minimum is destroyed in a saddle-node bifurcation with a specific nearby saddle, at $\rho$ between $1.9\times10^{-5}$ and $7.6\times10^{-4}$. The far saddles linked to camera retreat persist to 6--70 times the fold, at most $\rho\approx1.5\times10^{-2}$, and leave through the $180^\circ$ cut locus of the rotation error. We also report a local minimum confined to a 1\% window of $\rho$ near $180^\circ$ rotation and a rare collision with an object point. The fold stays below $\rho=0.1$ under depth-estimation errors of up to $\pm30\%$, and runs at twice the fold or more reach the goal under 3-pixel image noise. In a robot-in-the-loop simulation of a 7-DOF arm with image processing, pose estimation, latency and calibration errors, IBVS stops at the predicted minimum in all three tested geometries under nominal calibration, while the hybrid law with $\rho=0.1$ or $1$ converges from every start, including all runs under random calibration errors, once the pose estimator is guarded against drifting to a wrong solution. From ...
