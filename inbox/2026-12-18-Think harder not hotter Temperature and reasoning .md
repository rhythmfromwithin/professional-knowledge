---
interest: medium
link: https://arxiv.org/abs/2612.25263
next_step: skim
priority: low
slack_ts: '1797655705.784769'
source: cs.SE - Software Engineering
status: unread
title: Think harder, not hotter? Temperature and reasoning effort in LLM unit test
  generation
---
# Think harder, not hotter? Temperature and reasoning effort in LLM unit test generation
> 原文: [https://arxiv.org/abs/2612.25263](https://arxiv.org/abs/2612.25263)

arXiv:2612.25263v1 Announce Type: new
Abstract: Context: Unit-test generation with large language models means choosing a temperature and, for reasoning models, an effort level. Studies usually fix the first, omit the second, and judge tests by coverage or mutation score. Objective: We measure their effect on six outcomes: line and branch coverage, mutation score, pass rate, and historical-bug detection on whole files (strict) or tests passing on fixed code (green). Method: Six models produced 41,730 generations for 107 single-function BugsInPy bugs, varying temperature (0.0-1.0) and, on four models, effort. Prompts show fixed code, so detection means catching regressions. Results: Temperature mostly matters little: after correction, five of 36 linear effects remain, all 3- to 7-point declines on two models. Reasoning matters more. Over no reasoning, its highest level improves all six outcomes on three of four models and multiplies strict detection by 1.8-4.2, mostly through cleaner files, and green detection by 1.2-1.4. On files with a green test, coverage rises less than green detection on all four models, as does mutation score on three, partly because both started higher, though not detectably when only assertion failures count. At equal token cost, the lowest level beats extra non-reasoning samples on distinct bugs in 17 of 20 strict comparisons but only about half the green ones. With a different seed for each generation, temperature zero consistently repeated files for one of six models, and effort settings mean different things across vendors. Conclusions: For practitioners, reasoning pays off most when every test must pass. For researchers, coverage and mutation score can understate its effect.
