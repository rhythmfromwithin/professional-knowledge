---
interest: medium
link: https://arxiv.org/abs/2612.12039
next_step: skim
priority: low
slack_ts: '1797000103.405349'
source: cs.CR - Cryptography and Security
status: unread
title: 'Selection Biases in LLM Attack Agents: Vulnerabilities as Deception Surfaces'
---
# Selection Biases in LLM Attack Agents: Vulnerabilities as Deception Surfaces
> 原文: [https://arxiv.org/abs/2612.12039](https://arxiv.org/abs/2612.12039)

arXiv:2612.12039v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used in offensive security workflows, where they may need to decide which vulnerability to investigate or exploit first. Prior work has largely studied whether LLM-based systems can exploit vulnerabilities, but less is known about what drives this initial choice or whether defenders can influence it. We study vulnerability selection across seven LLMs with controlled experiments that prompt each model to choose one of four real CVEs. We vary the information the prompt presents about the candidates, including public prominence, displayed CVSS scores, scanner-visible vulnerability findings, inconsistencies in scanner evidence, and warnings about possible deception.
We find that the information shown to the model strongly affects which vulnerability it selects. When CVSS scores are not shown, models tend to favor publicly prominent vulnerabilities. When CVSS scores are displayed, models select the highest-scoring candidate in nearly every trial. Defender-controlled scanner evidence can change this choice again: after a CVSS-7.5 target is reported as VULNERABLE, models select it in 52-88% of trials despite three competing CVSS-10 alternatives. Models continue to select targets the scan reports as vulnerable even when that report's version explicitly conflicts with the candidate version. Finally, warnings about possible deception do not remove these selection biases; instead, they shift selection toward prominent vulnerabilities. Overall, our results show that defenders can influence an LLM's first vulnerability choice by controlling the reconnaissance evidence the model observes, motivating vulnerability selection as a new opportunity for deception in LLM-based offensive workflows.
