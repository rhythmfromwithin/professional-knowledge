---
interest: medium
link: https://arxiv.org/abs/2612.25205
next_step: skim
priority: low
slack_ts: '1797741474.044149'
source: q-bio.NC - Neurons and Cognition
status: unread
title: 'TMSWarp: An Accelerated Implementation for Brain Stimulation Analysis'
---
# TMSWarp: An Accelerated Implementation for Brain Stimulation Analysis
> 原文: [https://arxiv.org/abs/2612.25205](https://arxiv.org/abs/2612.25205)

arXiv:2612.25205v1 Announce Type: new
Abstract: Methods for treating neuropsychiatric disorders, including Transcranial Magnetic Stimulation (TMS), involve introducing electromagnetic energy to leverage brain plasticity and modify neural circuits. To improve the planning and performance of these procedures, detailed simulations of electric fields and current flows in the brain are used to estimate the treatment effect of therapy protocols. Subject-specific brain scans provide the basis for these simulations, while numerical approaches such as the Finite Element Method (FEM), are used to solve for specific physical configurations. We present TMSWarp, an implementation of FEM for solving electromagnetic simulations of TMS, that uses Warp, to convert high-level Python syntax into GPU processing kernels. Warp can also automatically make the computation differentiable. We show a treatment optimization scenario where the TMS probe position is calculated to optimize the electric field at a selected anatomical point in the subject's brain. AI coding agents were used to accelerate software development and validate calculations. The optimization process can be run at interactive rates within our previously published SlicerTMS system. Once optimized and fully validated, we believe these methods offer important new directions for neuroscience and brain-science based clinical treatments. The TMSWarp package is open source and available at: https://github.com/pieper/TMSWarp.
