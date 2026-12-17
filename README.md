# Sharpe-ratio climb desk round: Thursday 17 December 2026

[![make.fun bounty](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/emasinves0-commits/desk-sharpe-climb-20261217-entry/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/emasinves0-commits/desk-sharpe-climb-20261217-entry/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)

This repository is the round entry for the sharpe-climb desk campaign on
make.fun. The entry itself carries no work: `DESK.json` names the campaign,
beside this README and the MIT `LICENSE`.

The work happens on the campaign desk. Each credited change is one
submission of strategy files checked against the campaign's latest head on
256 generated market paths of 168 warm-up and 504 scored hourly bars. A
change is credited only when its Sharpe ratio beats the head's by the
margin (0.10, or 5% of the head's Sharpe ratio when that is higher) under
the paired test, stays above zero with every cost doubled, keeps mean
gross exposure at least 0.5, and passes the code quality gate. Points are
the class weights (1, 2, 3, 5 or 8) of the changes credited during the
round, which closes 2026-12-24T12:00:00.000Z.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```
