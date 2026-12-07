---
interest: medium
link: https://arxiv.org/abs/2612.06371
next_step: skim
priority: low
slack_ts: '1796629112.942129'
source: cs.CR - Cryptography and Security
status: unread
title: Cryptography for Secure Cooperation among AI Agents
---
# Cryptography for Secure Cooperation among AI Agents
> 原文: [https://arxiv.org/abs/2612.06371](https://arxiv.org/abs/2612.06371)

arXiv:2612.06371v1 Announce Type: new
Abstract: Cooperation between agents in AI systems can improve safety and efficiency, but communication between agents raises collusion and privacy concerns. Agents may hide information in ordinary-looking messages, and such steganography can be provably undetectable by monitoring. Messages sent between agents expose sensitive user information or enable providers to acquire knowledge and capabilities from one another's models through distillation.
We show how to convert any protocol between agents who can observe and act on a shared environment into a secure one. Our protocol routes all agent messages through a "connector," a simple non-AI program that can be checked for correctness. Each provider registers its model and prescribed randomness in advance. It then accompanies each reply with a "ZK-SNARG," a cryptographic certificate that lets the connector verify that the reply follows the registered computation. Fully homomorphic encryption (FHE) lets providers run their registered models directly on encrypted prompts and intermediate messages.
The combined effect is as if every provider ran its model exactly as registered and then deleted everything it learned from the interaction, with no need to trust the providers. What remains are inherent risks, those in the final output or actions of the models as registered. Besides showing how to apply these cryptographic tools, we adapt definitions of collusion-free secure multiparty computation to define security for multi-agent protocols in which agents can observe and act on a shared environment.
