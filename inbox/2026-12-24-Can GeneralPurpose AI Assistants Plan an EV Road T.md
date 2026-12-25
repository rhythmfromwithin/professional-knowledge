---
interest: medium
link: https://arxiv.org/abs/2612.37917
next_step: skim
priority: medium
slack_ts: '1798176864.484829'
source: cs.CY - Computers and Society
status: unread
title: Can General-Purpose AI Assistants Plan an EV Road Trip? A mechanically scored
  benchmark of ChatGPT, Claude and Gemini against a charging-aware planner
---
# Can General-Purpose AI Assistants Plan an EV Road Trip? A mechanically scored benchmark of ChatGPT, Claude and Gemini against a charging-aware planner
> 原文: [https://arxiv.org/abs/2612.37917](https://arxiv.org/abs/2612.37917)

arXiv:2612.37917v1 Announce Type: new
Abstract: General-purpose AI assistants are increasingly asked to plan electric-vehicle (EV) road trips, where a plausible-looking plan can strand a driver. We asked ChatGPT, Claude and Gemini, in their consumer web apps with web search on, to plan five EV road trips five times each (75 answers, 831 legs): a summer drive, a winter cross-country trip, a 6,000 lb tow, a winter crossing of the Rockies and a sparse-charger route. Every prompt fixed the same rules (start at 90%, never arrive below 10%, at most 10 hours a day, no hotel charging) and output table. Answers were scored by script only: each charger was checked against public station data and for compatibility, each leg's feasibility was checked two ways (an EPA-range rule and a charging-aware planner's energy model), and each plan was compared with the planner's. ChatGPT and Claude produced usable plans: 21 and 23 of 25 answers had no critical failure. Their stated arrival charges ran a median 3-4 points below the planner's model, and their few errors were Superchargers closed to other makes, one unnamed charger and five marginal winter or towing legs. Gemini produced usable plans in only 3 of 25 answers: 64 of its 170 legs failed the EPA-range rule, and its arrival charges ran a median 10 points above the planner's. Rerun at a high reasoning setting, the same model managed 7 of 25 (p = 0.29). The usable assistants' plans were slower than the planner's, not unsafe: ChatGPT added a median two days and 6 hours of charging to the winter crossing, and Claude routed it a median 281 miles longer. We release the prompts, answers, scoring scripts and decisions.
