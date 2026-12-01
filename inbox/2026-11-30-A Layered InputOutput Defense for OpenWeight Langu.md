---
interest: medium
link: https://arxiv.org/abs/2611.35031
next_step: skim
priority: low
slack_ts: '1796139399.025989'
source: cs.CR - Cryptography and Security
status: unread
title: A Layered Input-Output Defense for Open-Weight Language Models under Adaptive
  Jailbreak Attack
---
# A Layered Input-Output Defense for Open-Weight Language Models under Adaptive Jailbreak Attack
> 原文: [https://arxiv.org/abs/2611.35031](https://arxiv.org/abs/2611.35031)

arXiv:2611.35031v1 Announce Type: new
Abstract: Defenses that rewrite a language model's prompt or check its response are cheap and usually evaluated against a fixed set of attack prompts. That leaves out the attacker who tries again. We compare training-free defenses on two open-weight models under a fixed benchmark and under an attacker allowed ten attempts. Attack success rises by 8 to 40 percentage points once the attacker may try again, so a fixed benchmark overstates what these defenses provide, and on one model it ranks two of them in the wrong order. On Qwen, most of that rise remains when the attacker never sees the responses. We also combine existing input and output defenses into a layered defense that hardens every request and checks every response before release. It records the lowest attack success on both models and leaves refusal of unsafe requests unchanged, though false refusal rises by 10 to 18 points. An adaptive attacker still defeats it on up to 45.0% of behaviors. We release 664 attacks that succeeded against defended models.
