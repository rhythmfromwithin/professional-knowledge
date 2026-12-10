---
interest: medium
link: https://arxiv.org/abs/2612.11774
next_step: skim
priority: low
slack_ts: '1796911584.436069'
source: econ.GN - General Economics (AI Economics)
status: unread
title: 'Agents in the Archive: Does an Agentic Loop Improve LLM Transcription and
  Extraction of Historical Print?'
---
# Agents in the Archive: Does an Agentic Loop Improve LLM Transcription and Extraction of Historical Print?
> 原文: [https://arxiv.org/abs/2612.11774](https://arxiv.org/abs/2612.11774)

arXiv:2612.11774v1 Announce Type: cross
Abstract: When digitizing historical sources with Large Language Models, researchers usually let the model process a page in one request. But does performance improve if the model checks its output against the page? I introduce Mabillon, an open-source agent that zooms in on uncertain areas of each page and checks its output before going on to the next. On 120 printed pages from six sources including gazettes and city directories, it is compared with one call of the same model for six models, with the image and schema unchanged and the prompt differing only in the loop instructions. Two of the 12 comparisons are significant after correction for multiple comparisons, both driven by sources where one call clearly failed, producing a near-empty transcription or leaving out entries from its extraction. Claude Haiku 5.5 lowers its character error rate in transcription from 0.137 to 0.077, and GPT-6.1 Sol raises F1 over extracted entries from .903 to .948. In the other comparisons, the agent costs 1.97 to 9.35 times as much with no significant gain. Model choice matters more than workflow. With one call, character error rates range from 0.035 to 0.184 across models, compared to 0.216 with the Tesseract OCR engine. For historians, the agent is worth testing where a pilot shows such errors. Elsewhere, a good model and a random, hand-checked sample are more important for valid estimates.
