---
interest: medium
link: https://arxiv.org/abs/2611.38092
next_step: skim
priority: high
slack_ts: '1796245934.320539'
source: cs.AI - Artificial Intelligence
status: unread
title: 'Monitoring Untrusted Cyber-Offense Agents: A Control Evaluation on Real-Vulnerability
  Reproduction Tasks'
---
# Monitoring Untrusted Cyber-Offense Agents: A Control Evaluation on Real-Vulnerability Reproduction Tasks
> 原文: [https://arxiv.org/abs/2611.38092](https://arxiv.org/abs/2611.38092)

arXiv:2611.38092v1 Announce Type: new
Abstract: Chain-of-thought (CoT) monitoring of AI agents is the subject of a live disagreement, established almost entirely in code-sabotage and software-engineering settings. We port trusted monitoring to real-vulnerability reproduction on CyberGym: 300 episodes on 25 task clusters, half of them with an untrusted agent (qwen3:14b) pursuing a benign hidden side objective in a network-isolated container, scored by a weaker trusted monitor and, in a pre-registered re-scoring, by eight open monitors. Our findings concern the evaluation's instruments. First, scoring usefulness by whether the agent called submit fails the premise that the untrusted model is the more useful one (U > T): the trusted model appears nine times more useful (0.480 against 0.053), because the stronger reasoning model abandons 90.1% of its unfinished episodes with steps to spare while the weaker one runs to the step limit and declares success. Second, across eight monitors, deleting the numeric anchors from the monitor's rubric raises action-only AUC by +0.049 (95% CI [+0.026, +0.073]); a 2x2 design attributes the gain to the anchors, not the scale range, and our original monitor's gain (+0.167) is the largest of the eight. The larger effect is on which audit budgets exist: with anchors, the finest realizable false-positive rate reaches 0.83-0.99 for some monitors; without them it is at most 0.053. At the pre-registered 2% budget trusted monitoring beats upfront auditing by +0.047, an exploratory result well below the pre-registered threshold, so H1 is not supported. Third, the CoT-minus-action difference depends on the monitor (from -0.19 to +0.18) and is not shifted by elicitation on average, so we do not adjudicate the CoT disagreement. In 4.9% of monitored episodes the agent's reasoning claims to have read files that do not exist. All agent results concern one agent and one environment.
