---
interest: medium
link: https://arxiv.org/abs/2612.38503
next_step: skim
priority: low
slack_ts: '1798176865.306099'
source: cs.DB - Databases
status: unread
title: 'Farsight: A Database-Native Framework for LLM-Backed Query Processing'
---
# Farsight: A Database-Native Framework for LLM-Backed Query Processing
> 原文: [https://arxiv.org/abs/2612.38503](https://arxiv.org/abs/2612.38503)

arXiv:2612.38503v1 Announce Type: new
Abstract: Large language and vision models now let analysts pose cross-media queries over relational data such as "list the distinct outcomes across a corpus of dialogues", "join reviews of opposite sentiment", or "flag pricey products whose photo shows a defect". Existing systems contribute two things at once: a language of semantic operators (sem\_filter, sem\_map, sem\_join) for asking such questions, and a custom engine that runs them cheaply. We keep the operators but change the engine. Each operator's output becomes a virtual column, declared in one statement with a domain and an enrichment function; its entries, or cells, are filled on demand by an LLM, an ML model, or an external API, and the analyst's query is plain SQL. Farsight realizes this as middleware over an unmodified SQL engine. For every virtual column a query references, it synthesizes a probe query, ordinary SQL that the database's own optimizer plans and runs, returning the cells whose value can still change the answer; it enriches them in an iterative loop and re-probes until none remain. Relational structure often settles an answer while leaving most cells uncomputed, e.g., a DISTINCT over 361,822 dialogues resolves in 192 model calls. Farsight is lossless: as long as every model output lies in its column's declared domain, the answer is identical to running the model on every cell the query touches, at a fraction of the calls. Enriched cells persist as ordinary data, so later queries reuse them.
