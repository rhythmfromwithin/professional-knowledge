---
interest: medium
link: https://arxiv.org/abs/2612.17488
next_step: skim
priority: low
slack_ts: '1797420914.519549'
source: cs.CR - Cryptography and Security
status: unread
title: Learning from Modular Bits with an Application to Post-Quantum Encryption
---
# Learning from Modular Bits with an Application to Post-Quantum Encryption
> 原文: [https://arxiv.org/abs/2612.17488](https://arxiv.org/abs/2612.17488)

arXiv:2612.17488v1 Announce Type: new
Abstract: A single observation of $cx\bmod p$ at a known nonzero input $x$ reveals the multiplier $c$ by division in the prime field $\mathbb F\_p$. Suppose we observe products at many inputs, but each observation reveals only one bit, always in the same prescribed position. Can we find a multiplier consistent with all the observed bits? The problem deciding whether such a multiplier exists is called \emph{Learning from Modular Bits} problem. For every efficiently chosen bit position $i$, we prove that $\mathsf{Learning}$-$\mathsf{from}$-$\mathsf{Modular}$-$\mathsf{Bits}\_i$ is $\mathsf{NP}$-hard in the worst case under randomized polynomial-time reductions. A randomized polynomial-time algorithm that recovers a consistent multiplier with a nonnegligible probability on every realizable list would imply $\mathsf{NP}=\mathsf{RP}$. We reduce a constant-gap promise version of directed simultaneous Diophantine approximation ($\mathsf{DSDA}$) to $\mathsf{Learning}$-$\mathsf{from}$-$\mathsf{Modular}$-$\mathsf{Bits}\_i$.
We also construct a public-key encryption scheme whose public labels are the least significant bits of modular products with a private multiplier $c$. Recovering $c$ with nonnegligible probability, or predicting the message bit in a fresh ciphertext with nonnegligible advantage, would suffice to solve the worst-case gap shortest vector problem $\mathsf{GapSVP}\_\gamma$. The reductions are classical and use the decision version of scalar learning with errors. For every sufficiently large $n$-bit public prime, the lattice dimension is $\ell=\lfloor\sqrt{n-1}\rfloor$ and the approximation factor is $\gamma(\ell)=\widetilde O(\ell^{11/2})$.
