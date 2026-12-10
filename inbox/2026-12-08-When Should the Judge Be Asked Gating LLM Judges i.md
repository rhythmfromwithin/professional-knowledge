---
interest: medium
link: https://arxiv.org/abs/2612.08485
next_step: skim
priority: low
slack_ts: '1796911583.648739'
source: cs.SE - Software Engineering
status: unread
title: When Should the Judge Be Asked? Gating LLM Judges in Rule-Based Root-Cause
  Attribution for Agent Failures
---
# When Should the Judge Be Asked? Gating LLM Judges in Rule-Based Root-Cause Attribution for Agent Failures
> 原文: [https://arxiv.org/abs/2612.08485](https://arxiv.org/abs/2612.08485)

arXiv:2612.08485v1 Announce Type: new
Abstract: When an AI agent fails, developers need the step that caused the failure, not where it became visible. Debugging tools pair cheap rules with a costly large language model (LLM) judge, but when to trust the judge is usually an untested constant. This is a cost-and-trust study, not a new method. Holding engine and judge fixed, we compare nine policies for when to consult the judge, using Tracedown, our open-source debugger, on 184 failed Who&When runs, 499 tau-bench runs and 106 TraceElephant runs. Asking the judge only when the rules are unsure (66 of 126 algorithm-generated runs) doubles exact step accuracy on algorithm-generated runs, from 21.4% to 42.9%, at 0.52 calls per run, but lifts hand-crafted runs only from 19.0% to 24.1%. Asking every time adds 2.4 to 4.0 points for 1.9 times the calls (not significant after correction). Top-three restriction lowers accuracy; voting adds under one point. On tau-bench the rules alone reach 73.6% and the judge never exceeds them (68.9% to 73.1%, five runs). The judge's help sits in short logs and at one rule score (0.50); the two overlap, so we cannot say which matters (exploratory). On TraceElephant the gate lifts step accuracy from 8.5% to 24.9% (+16.4 points), but not measurably on SWE-Agent (44 runs). Builders should test a gate on labeled failures first: it may track log length, not the rule score. Results rest on one engine we wrote, mechanical tau-bench labels (50 checked by one author), one main judge family and exploratory analyses.
