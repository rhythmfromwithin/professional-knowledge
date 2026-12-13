---
interest: medium
link: https://arxiv.org/abs/2612.15625
next_step: skim
priority: high
slack_ts: '1797166736.459859'
source: cs.AI - Artificial Intelligence
status: unread
title: 'ChEBI2Logic: Natural Language to Logic Translation for Chemical Classification'
---
# ChEBI2Logic: Natural Language to Logic Translation for Chemical Classification
> 原文: [https://arxiv.org/abs/2612.15625](https://arxiv.org/abs/2612.15625)

arXiv:2612.15625v1 Announce Type: new
Abstract: Chemical ontologies such as the Chemical Entities of Biological Interest (ChEBI) provide structured taxonomies for organizing chemical knowledge, but manually extending these taxonomies to new molecules remains a scalability challenge. We propose ChEBI2Logic, a pipeline for automatically translating natural language definitions of chemical classes in ChEBI into formal logic for rule-based and explainable chemical classification. ChEBI2Logic uses multi-shot LLM prompts with multiple feedback loops to generate and automatically validate logical definitions. As logical formalisms, ChEBI2Logic uses first-order logic (FOL) with TPTP syntax or ASP with gringo syntax.
The result is a classification system that is by design modular (auxiliary predicates are automatically generated and shared across definitions) and platform-independent (the definitions come in a standardized syntax which can be parsed by various tools). Besides classification, the definitions can also be used to verify ontological relations directly and identify new relations.
We evaluate ChEBI2Logic on 367 ChEBI classes using different LLMs. Among these models, Claude Opus 5.5 with gringo syntax achieves the strongest performance. In comparison to C3PO, a suite of LLM-generated Python classifiers, ChEBI2Logic achieves a higher F1 score (+17.4 pp macro F1 comparing the best individual runs, +5.4 pp comparing the ensembles). Our analysis identifies challenges for logic-based chemical classification. Overall, these results demonstrate the feasibility of natural language to logic translation for chemical classification.
