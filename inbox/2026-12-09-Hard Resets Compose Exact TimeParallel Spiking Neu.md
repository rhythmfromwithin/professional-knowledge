---
interest: medium
link: https://arxiv.org/abs/2612.11799
next_step: skim
priority: low
slack_ts: '1797000096.616679'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: 'Hard Resets Compose: Exact Time-Parallel Spiking Neurons via Piecewise-Affine
  Map Scans'
---
# Hard Resets Compose: Exact Time-Parallel Spiking Neurons via Piecewise-Affine Map Scans
> 原文: [https://arxiv.org/abs/2612.11799](https://arxiv.org/abs/2612.11799)

arXiv:2612.11799v1 Announce Type: new
Abstract: How does the reset rule determine whether a spiking neuron can be parallelized efficiently across time? The hard reset of a leaky integrate-and-fire (LIF) neuron is widely viewed as preventing time-parallelism, prompting methods that drop, soften, relax, or restart it. We show this is unnecessary in discrete time. An L-step hard-reset state map is affine below a threshold and piecewise constant above it, with at most L+1 pieces, and closed under composition, making the recurrence an associative scan over piecewise-affine maps. We derive a closed form, prove tightness, and give an optimal O(n\_F + n\_g) composition operator (O(T log T)-work, O(log^2 T)-depth exact tree scan). By contrast, subtractive soft reset has a tight quadratic bound 1 + L(L+1)/2, while order-reversing or expanding resets grow exponentially. For random inputs, unmerged first-spike intervals follow fluctuation theory (1 + 2 sqrt(L/pi) at zero drift for symmetric laws), and reachable-domain pruning leaves 2-5 pieces. On equal-workload single-neuron fitting of 69 firing Allen cortical cells (T ~ 1.4e5), our zero-repair GPU scan matches serial spikes bit-for-bit (69/69) and accelerates full training iterations by a paired median 6.17x on a dedicated host (95% CI [5.98, 6.28]; 1.66x shared host), whereas enforcing bit-exact subthreshold membrane potentials needs 1 repair round on active windows but 58-134 across zero-current pauses due to a float32 dead-zone. At N = 1, T = 2^26, forward+backward accelerates 335x over tuned GPU serial (62.7x over -O3 C); at large batch\*width, serial wins and a dispatcher selects it. Exact adaptive-threshold LIF (ALIF) fitting also improves +/-4 ms spike timing over published Allen GLIF 5 models across 925 cells.
