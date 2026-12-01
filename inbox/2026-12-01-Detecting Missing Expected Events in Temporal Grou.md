---
interest: medium
link: https://arxiv.org/abs/2611.38002
next_step: skim
priority: medium
slack_ts: '1796139413.043309'
source: cs.CV - Computer Vision
status: unread
title: Detecting Missing Expected Events in Temporal Grounding with Opposite-Action
  Videos
---
# Detecting Missing Expected Events in Temporal Grounding with Opposite-Action Videos
> 原文: [https://arxiv.org/abs/2611.38002](https://arxiv.org/abs/2611.38002)

arXiv:2611.38002v1 Announce Type: new
Abstract: A video-language grounder should be able to detect both when an event occurs and when it does not occur, which is an omission anomaly. However, previous tests involve either unrelated videos or language model edited sentences. The latter can be identified based on their content. We maintain the original sentences, and pair them with videos annotated to indicate that the event does not occur. These may show the opposite event occurring. Annotations were verified by human raters on a sample. On a held out test set, six video-language grounders from three model families flag videos showing opposite events less frequently (by 26.8 to 43.4 percentage points) than unrelated videos. When a grounder is trained to reject altered sentences, it performs better than the baseline model on that altered sentence benchmark, but not on the opposite-action videos. A previously existing training-free test, which asks the same yes/no question with frames in order and reversed, can catch many of these missed examples at the cost of approximately 5 additional false alarms per 100 original videos. Real videos showing opposite events should be included in tests of detecting event absence.
