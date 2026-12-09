---
title: "Graph-Grounded Multimodal Agent for Trustworthy Power-Line Operations and Maintenance"
source: "cs.AI - Artificial Intelligence"
link: https://arxiv.org/abs/2612.11766
priority: high
status: unread
interest: medium
next_step: skim
---
# Graph-Grounded Multimodal Agent for Trustworthy Power-Line Operations and Maintenance
> 原文: [https://arxiv.org/abs/2612.11766](https://arxiv.org/abs/2612.11766)

arXiv:2612.11766v1 Announce Type: new
Abstract: Trustworthy operations and maintenance (O&M) decision support for power transmission infrastructure requires more than detecting faults in UAV imagery: defects must be linked to component information, severity, engineering knowledge, and operational risk. We propose a graph-grounded, physics-aware multimodal agentic framework that combines three evidence streams: structured visual claims from a fine-tuned YOLO model and a vision-language model adapted through Many-Shot In-Context Learning; an expert-curated knowledge graph of components, defects, severities, failure modes, engineering standards, risks, and maintenance actions; and physics-informed simulation data demonstrated through a reduced-order Stockbridge-damper case study. An agentic workflow validates visual claims against graph and physics evidence, then generates severity-conditioned maintenance actions and work orders under deterministic guardrails. The resulting decisions are auditable and traceable from image to work order. On a held-out validation set of 51 samples, the perception pipeline achieved an F1 score of 0.83. Human evaluation of 11 work orders yielded a knowledge-graph-supported faithfulness score of 0.88. Faithfulness measures consistency with retrieved graph evidence rather than correctness against physical assets or engineering standards. These results demonstrate the feasibility of evidence-grounded, traceable O&M decision support; engineering correctness and broader operational generalisation require further validation.
