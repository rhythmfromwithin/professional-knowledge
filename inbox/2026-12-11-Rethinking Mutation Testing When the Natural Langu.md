---
interest: medium
link: https://arxiv.org/abs/2612.16085
next_step: skim
priority: low
slack_ts: '1797166740.748329'
source: cs.SE - Software Engineering
status: unread
title: Rethinking Mutation Testing When the Natural Language Specification Is the
  Program
---
# Rethinking Mutation Testing When the Natural Language Specification Is the Program
> 原文: [https://arxiv.org/abs/2612.16085](https://arxiv.org/abs/2612.16085)

arXiv:2612.16085v1 Announce Type: new
Abstract: In AI-assisted software development, developers increasingly write, review, and revise natural language (NL) specifications while implementations are regenerated from them. This shift raises a specification-adequacy question: do the tests exercise what the specification says? We propose SpecMut, which injects small faults into an NL specification, regenerates code from each mutated specification, executes the tests, and maps killed mutants back to specification clauses and tests. The resulting clause-test matrix yields Specification Coverage (SC), measuring which clauses have killed-mutant evidence, and Grounding Ratio (GR), measuring which tests are affected by killed clause mutations. We evaluate SpecMut on LiveCodeBench and HumanEval+. Across 207 reference-valid benchmark tasks, SpecMut produces 1,930 clauses and 4,090 evaluable NL-spec mutants. Benchmark tests kill 1,562 mutants, with a mean GR of 92.0% but a mean SC of only 39.4%, showing that strong tests can still leave many specification clauses without killed-mutant evidence. Survivor diagnosis shows why: most survivors are not direct weak-test signals, but cases where the generated program does not faithfully reflect the mutated requirement. Diagnosis also changes the action: some survivors guide tests that improve SC, while many others reveal redundant specification context or generator insensitivity to stated requirements.
