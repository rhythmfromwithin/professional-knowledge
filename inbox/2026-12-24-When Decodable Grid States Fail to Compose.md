---
interest: medium
link: https://arxiv.org/abs/2612.37803
next_step: skim
priority: high
slack_ts: '1798263032.201369'
source: cs.LG - Machine Learning
status: unread
title: When Decodable Grid States Fail to Compose
---
# When Decodable Grid States Fail to Compose
> 原文: [https://arxiv.org/abs/2612.37803](https://arxiv.org/abs/2612.37803)

arXiv:2612.37803v1 Announce Type: new
Abstract: Can a model compute the right intermediate result and still fail to use it? Models often struggle to combine operations they have learned individually. We investigate where these failures arise in Transformers that execute sequences of operations on synthetic grids. On previously unseen pairs of familiar operations, the model's own output head recovers the correct intermediate grid in 98.2% of trials, yet final accuracy is only 43.5%. We freeze the model and feed its intermediate prediction back through the original input encoder. This simple intervention raises final accuracy to 81.9%, close to what the model achieves when given the correct intermediate grid. In separate training experiments, we find that learning to transform continuous hidden states also improves composition without requiring explicit intermediate predictions. Our findings reveal a gap between the information a model can decode from its intermediate states and its ability to use that information in subsequent computation.
