---
interest: medium
link: https://arxiv.org/abs/2612.17415
next_step: skim
priority: medium
slack_ts: '1797420914.655059'
source: cs.DC - Distributed Computing
status: unread
title: 'MFAST-Chain: A Tradability-Screened Expert System for On-Chain Event Trading'
---
# MFAST-Chain: A Tradability-Screened Expert System for On-Chain Event Trading
> 原文: [https://arxiv.org/abs/2612.17415](https://arxiv.org/abs/2612.17415)

arXiv:2612.17415v1 Announce Type: new
Abstract: Decentralized exchanges generate transparent high-frequency trading traces, but those traces are not automatically usable as trading decisions. This paper develops MFAST-Chain, a tradability-screened expert system that converts Ethereum DEX activity into token-hour event observations, applies liquidity and participation screens, predicts short-horizon token returns, explains model behavior, and ranks deployable alerts. Using DEX trade data from January 1, 2024 through January 31, 2026, the final panel contains 551,288 token-hour observations across 1,907 token addresses and 1,791 token symbols. Each row summarizes volume, buy and sell pressure, transaction count, wallet participation, pool breadth, order imbalance, and VWAPbased prices. Forward returns are measured at 1-, 6-, 24-, and 72-hour horizons, with coverage above 98%. Event-definition audits show that broad activity screens are too loose, whereas rules combining volume, directional pressure, trader attention, and pool breadth produce forecast-relevant event domains. In a chronological train-2024/test-2025-2026 design, XGBoost reaches AUC 0.736 and balanced accuracy 0.668 for the 1-hour target; a logistic baseline reaches AUC 0.687 and accuracy 0.656. Walk-forward validation confirms that predictive value is concentrated at 1-hour and 6-hour horizons and weakens by 72 hours. A no-leakage deployment audit further shows that ranked alerts remain sensitive to stable/wrapped-asset exclusions and cost haircuts. The contribution is a measurement-centered expert-system architecture for turning noisy on-chain traces into validated, interpretable, ranked decision support.
