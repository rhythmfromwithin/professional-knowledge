---
interest: medium
link: https://arxiv.org/abs/2612.19616
next_step: skim
priority: medium
slack_ts: '1797485418.131329'
source: cs.DC - Distributed Computing
status: unread
title: 'LegoMPS: Transparent Multi-Tenant GPU Sharing with CUDA-Error Isolation and
  Elastic Resource Reallocation'
---
# LegoMPS: Transparent Multi-Tenant GPU Sharing with CUDA-Error Isolation and Elastic Resource Reallocation
> 原文: [https://arxiv.org/abs/2612.19616](https://arxiv.org/abs/2612.19616)

arXiv:2612.19616v1 Announce Type: new
Abstract: Consolidating latency-sensitive (LS) inference alongside best-effort (BE) batch workloads on one GPU cuts infrastructure cost only if SM capacity adjusts to demand spikes within seconds and one tenant's CUDA faults never disrupt peers. Existing NVIDIA primitives force a binary trade-off: dynamic multiplexing places clients inside one shared failure domain, whereas spatial partitioning locks SM splits permanently.
This conflict arises because CUDA contexts couple resource ownership with execution fate. We present LegoMPS, a transparent GPU-sharing system built on split-context execution: each application preserves a private non-MPS host context for buffers and handles, while kernels execute inside replaceable executor contexts spanning pre-warmed SP-MPS tiers. Reallocating SMs becomes zero-copy user-space routing across tiers without GPU-kernel edits, needing at most a minimal (<10 LOC) host SLO hook for burst-aware scheduling. To eliminate RPC overhead and per-tier code duplication, LegoMPS writes packets directly to exported executor queues, shares one globals heap beside a single read-only instruction buffer across tiers, and coordinates transitions via two-phase drains. To close escaping faults, LegoMPS applies load-time SASS sealing, separates DMA copy queues, extends nvidia-uvm across Open-Module GPUs, and pairs executors with raw-syscall guardians.
On A100, LegoMPS tracks native CUDA Graphs within 1% and runs eager PyTorch at 0.91-1.01x native (versus 1.28-3.57x forwarding over legacy-cuDNN native, up to 5.71x default native), holding code memory flat across tiers. Untuned dynamic routing sustains 95.7-98.5% burst SLO attainment, while live inference survives 18/18 faults and kills on each of A100, RTX 4500 Ada, and RTX 3090 with zero corrupted outputs.
