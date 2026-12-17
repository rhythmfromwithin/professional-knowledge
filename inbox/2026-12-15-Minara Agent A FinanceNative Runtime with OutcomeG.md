---
interest: medium
link: https://arxiv.org/abs/2612.19065
next_step: skim
priority: medium
slack_ts: '1797485418.589429'
source: cs.DC - Distributed Computing
status: unread
title: 'Minara Agent: A Finance-Native Runtime with Outcome-Gated Self-Improvement'
---
# Minara Agent: A Finance-Native Runtime with Outcome-Gated Self-Improvement
> 原文: [https://arxiv.org/abs/2612.19065](https://arxiv.org/abs/2612.19065)

arXiv:2612.19065v1 Announce Type: new
Abstract: Financial agents connect research, artifact production, and execution across sessions. These workflows require coherent authorization, persistent context, and feedback from outcomes that emerge after a decision. We present Minara Agent, a finance-native runtime that integrates these requirements through shared tools, execution controls, and outcome-gated self-improvement. Host policy enforces permission tiers, scoped confirmation, and spending limits at tool dispatch. Volatility-ordered context preserves reusable prompt prefixes, while deferred tool loading and compaction manage long-running sessions. A persistent methodology store records quantitative rules, links their use to executed trades, and promotes newly learned rules when scored outcomes satisfy a Wilson-bound eligibility test. Budgeted multi-agent analysis supports portfolio decisions within the same runtime. We evaluate Minara, OpenClaw, Hermes, and Claude Code across seven benchmarks and three base models, covering financial reports, web research, spreadsheets, prompt-injection resistance, workspace execution, procedural skills, and terminal tasks. Minara leads FinReportBench under all three models, with composite scores of 51.3, 51.4, and 50.4. With GPT-5.6 Luna Pro, it leads BrowseComp accuracy at 66.50% and SpreadsheetBench 2 overall accuracy at 22.90%. On Terminal-Bench v2.1, it ranks in the top two under every model and first with Qwen; its GPT configuration has the lowest median latency and cost per task among the four harnesses.
