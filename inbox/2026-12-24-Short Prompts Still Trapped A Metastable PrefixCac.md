---
interest: medium
link: https://arxiv.org/abs/2612.37815
next_step: skim
priority: medium
slack_ts: '1798176867.938989'
source: cs.DC - Distributed Computing
status: unread
title: 'Short Prompts, Still Trapped: A Metastable Prefix-Cache Failure in vLLM'
---
# Short Prompts, Still Trapped: A Metastable Prefix-Cache Failure in vLLM
> 原文: [https://arxiv.org/abs/2612.37815](https://arxiv.org/abs/2612.37815)

arXiv:2612.37815v1 Announce Type: new
Abstract: AI agents resend their growing conversation on every turn, so serving engines keep the computed state of earlier turns in GPU memory; this is the prefix cache. Recent reports describe a metastable failure: a short burst pushes the conversations out of the cache, and the engine stays without it long after the burst ends, at a load it handled before. By our estimate, those reports used prompts that grew past 10 thousand tokens, at loads at least 1.35 times what the engine serves without its cache. We find it with prompts of 2 to 4 thousand tokens, at only 1.11 times. We served Qwen3-4B with vLLM 0.32.0 on one RTX 3090, each turn waiting for the previous reply, as an agent's does. In a test fixed in advance, a three-minute burst of unrelated single requests, each sharing nothing with the conversations, left the engine without its cache for all 75 minutes we watched, in 4 of 4 runs on screened schedules; without the burst, it kept its cache. The median wait for the first token rose from 0.1 s to about three minutes. Cutting the load to a little over half of what the engine serves without its cache cleared the queue in 40 to 50 minutes; then the cache came back and the original load ran normally. Whether a test saw the failure depended on how turns were released: on five other seeds with the same burst, turns sent on a fixed schedule, without waiting for the reply, recovered in 5 of 5, though such a turn could start before the previous reply ended, which no agent does. The state fits the usual definition of a metastable failure, though one of the six conditions we set in advance did not hold. It is not a second steady state: its backlog kept growing. Short prompts are therefore no guarantee of safety: load tests should include a burst and watch long enough for recovery. Results cover one configuration, chosen so the failure could appear, with one model, one GPU and synthetic conversations.
