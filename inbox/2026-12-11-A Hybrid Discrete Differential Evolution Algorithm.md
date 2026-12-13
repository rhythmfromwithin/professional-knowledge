---
interest: medium
link: https://arxiv.org/abs/2612.16315
next_step: skim
priority: low
slack_ts: '1797166734.392229'
source: cs.NE - Neural and Evolutionary Computing
status: unread
title: A Hybrid Discrete Differential Evolution Algorithm with Tardiness-Guided Destroy-and-Repair
  Local Search for the Customer Order Scheduling Problem with Missing Operations
---
# A Hybrid Discrete Differential Evolution Algorithm with Tardiness-Guided Destroy-and-Repair Local Search for the Customer Order Scheduling Problem with Missing Operations
> 原文: [https://arxiv.org/abs/2612.16315](https://arxiv.org/abs/2612.16315)

arXiv:2612.16315v1 Announce Type: new
Abstract: This paper addresses the customer order scheduling problem with missing operations, in which a customer order need not be processed on every machine and the objective is to minimize the total tardiness of the orders. The problem is $\mathcal{NP}$-hard and the size of its search space makes exact optimization impractical for the instances encountered in industrial practice. In this paper, we have proposed a hybrid discrete differential evolution algorithm for this problem. The mutation and crossover operators are designed by considering the permutation structure of the solution, and the inheritance ratio of the crossover is adjusted according to the difference in fitness between the two parents. The evolutionary search is hybridized with a destroy-and-repair local search in which orders are selected for removal by a weighting that combines the tardiness of an order with its position in the sequence, so that an order which finishes on time but delays the orders placed after it also becomes a candidate for relocation. All parameters of the proposed algorithm are calibrated using iterated racing. The proposed approach is tested on the 640 benchmark instances of de~Abreu et~al.~\cite{DEABREU2022101149}, which are the standard benchmark instances for this problem in the literature, and is compared with the ten methods reported for the same benchmark. The computational results show that the proposed algorithm obtains an average relative deviation index of 0.10 against 0.48 for the best of the existing methods, and returns the best known solution for 71.72\% of the instances against 21.88\% for the state-of-the-art approach. The improvement is statistically significant according to the Wilcoxon signed-rank test, and is obtained while consuming about one tenth of the computation time allowed to the competing methods.
