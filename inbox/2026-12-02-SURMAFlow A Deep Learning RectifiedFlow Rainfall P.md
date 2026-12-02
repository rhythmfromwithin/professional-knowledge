---
interest: medium
link: https://arxiv.org/abs/2612.00005
next_step: skim
priority: high
slack_ts: '1796245956.627579'
source: cs.LG - Machine Learning
status: unread
title: 'SURMA-Flow: A Deep Learning Rectified-Flow Rainfall Prior with Gauge and Satellite
  Guidance for 5-km Daily Analysis over Bangladesh'
---
# SURMA-Flow: A Deep Learning Rectified-Flow Rainfall Prior with Gauge and Satellite Guidance for 5-km Daily Analysis over Bangladesh
> 原文: [https://arxiv.org/abs/2612.00005](https://arxiv.org/abs/2612.00005)

arXiv:2612.00005v1 Announce Type: new
Abstract: Daily rainfall analyses for Bangladesh must reconcile coarse gauge analyses, satellite retrievals and two uneven national gauge networks. SURMA-Flow (Score-guided Unified Rainfall Modeling and Assimilation with Rectified Flow) separates a learned rainfall prior from observation assimilation. The prior is a conditional rectified-flow U-Net trained on 1981-2018 CHIRPS fields given CPC precipitation, ERA5 atmospheric state, terrain and season. At analysis time the weights are frozen and each sampling step is nudged by a joint likelihood of Bangladesh Meteorological Department (BMD) and Bangladesh Water Development Board (BWDB) gauges and 0.4-degree IMERG area means, producing 30-member ensembles on a 0.05-degree grid. We evaluate the whole generated test archive, 489 dates in the 2021-2024 wet seasons, at 132 gauges withheld from assimilation (29,401 station-days). Assimilation reduces fair continuous ranked probability score from 8.77 to 6.26 mm/day and RMSE from 20.8 to 17.1 mm/day. On identical station-days the analysis RMSE is 12%, 28% and 30% lower than native 0.1-degree IMERG, same-day CPC and CHIRPS, and it is the most accurate estimate at 83% of gauges, in every year, and for monthly and seasonal means; its ensemble is also more informative than direct interpolation of the assimilated gauges (CRPS 33% lower). The verification gauges are excluded only from SURMA-Flow: CPC, CHIRPS and IMERG all use gauge data and may already contain them. The ensemble is too narrow (72.7% coverage of a nominal 90% interval) and heavy rain is underestimated, as in all the products compared.
