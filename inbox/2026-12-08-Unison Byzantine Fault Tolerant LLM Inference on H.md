---
interest: medium
link: https://arxiv.org/abs/2612.08359
next_step: skim
priority: medium
slack_ts: '1796911583.418869'
source: cs.DC - Distributed Computing
status: unread
title: 'Unison: Byzantine Fault Tolerant LLM Inference on Heterogeneous GPUs'
---
# Unison: Byzantine Fault Tolerant LLM Inference on Heterogeneous GPUs
> 原文: [https://arxiv.org/abs/2612.08359](https://arxiv.org/abs/2612.08359)

arXiv:2612.08359v1 Announce Type: new
Abstract: Users, agents, and third parties increasingly act on LLM output, yet they cannot check that it is what the model computes. Byzantine fault-tolerant (BFT) replication lets independent providers vouch for a computation, assuming that correct replicas return the same result. However, GPUs of different types compute different bits for the same request. We present Unison, a BFT inference system in which providers with different GPUs serve LLM sessions and certify every step. Unison makes providers agree on a specification of inference rather than on an implementation. This specification is a canonical function built on exact integer arithmetic that GPUs accelerate. GPUs of multiple vendors compute it bit for bit, and it changes no answer on the dense models we evaluate. Unison then introduces verified generation, a protocol in which f+1 matching statements certify each step's output and state without running consensus. No party can steer the sampling of a step. Finally, Unison keeps latency low by separating generation from verification: one provider generates and the others only check its output. That provider can implement the canonical function by drafting tokens with a stock engine and checking them on a second GPU. Exactness costs mostly GPUs. After a session's first step, drafting keeps request-to-certificate latency at 1.11-1.24x stock vLLM's on Llama-3.1-8B, from 8k to 128k tokens. Offline, exact execution on one H100 delivers 3.8-6.5x fewer tokens per GPU than stock vLLM.
