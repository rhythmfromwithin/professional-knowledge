---
interest: medium
link: https://arxiv.org/abs/2612.11718
next_step: skim
priority: low
slack_ts: '1797000098.944349'
source: cs.DB - Databases
status: unread
title: Let's Invert It! From RDF to Relational Data with R2RML
---
# Let's Invert It! From RDF to Relational Data with R2RML
> 原文: [https://arxiv.org/abs/2612.11718](https://arxiv.org/abs/2612.11718)

arXiv:2612.11718v1 Announce Type: new
Abstract: Knowledge graph construction from relational databases relies on mapping languages, such as R2RML, to transform source data into RDF. While the forward transformation is well investigated, the backwards transformation of reconstructing the original data from an RDF graph using the same mapping remains largely unexplored. This paper presents an algorithm for R2RML mapping inversion that generates SPARQL queries from the mapping document to reconstruct the source data, along with a proof-of-concept implementation. We validate the algorithm against the W3C R2RML test suite applied in reverse: all test cases with well-formed and supported mappings that preserve column information are correctly inverted, while the remaining cases, which reveal unsupported features and information loss that prevent reconstruction, are analyzed. Based on these results, we discuss the conditions under which R2RML mappings can be inverted and the structural factors that prevent inversion.
