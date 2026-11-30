# Backtest report

Out-of-sample predictions from 2020-21; test seasons 2023-24, 2024-25, 2025-26, 2026-27.
All choices below were made on seasons before 2023-24.

## 1. Choices made on pre-test data

Blend weight on Elo (tune seasons ['2021-22', '2022-23']): **0.5** (log loss 1.0082; Elo only 1.0108, Dixon-Coles only 1.0108)

Calibration choice: calibrators fitted on 2020-21..2022-23 (exclusive), scored on 2022-23 (7044 matches). Log loss:

| base | none | isotonic | platt |
|---|---|---|---|
| Elo | 1.0067 | 1.0088 | 1.0063 |
| Dixon-Coles | 1.0078 | 1.0103 | 1.0082 |
| Elo + Dixon-Coles blend | 1.0048 | 1.0062 | 1.0053 |

Gradient boosting (no odds), 2022-23: 1.0100
Bookmaker, 2022-23: 0.9874

Chosen calibration per base: {'elo': 'platt', 'dixon_coles': 'none', 'blend': 'none'}
**Pre-registered production model: Elo + Dixon-Coles blend (calibration: none)**

## 2. Test period: 2023-24, 2024-25, 2025-26, 2026-27 (23715 matches)

Overall (lower log loss / Brier is better):

| model | log loss | Brier | accuracy |
|---|---|---|---|
| Bookmaker (closing, margin removed) | nan | nan | 51.6% |
| Elo | 1.0084 | 0.6033 | 49.7% |
| Elo + Platt calibration | 1.0077 | 0.6029 | 49.8% |
| Dixon-Coles | 1.0109 | 0.6049 | 49.9% |
| Elo + Dixon-Coles blend **(production)** | 1.0071 | 0.6025 | 50.0% |
| Gradient boosting (no odds) | 1.0088 | 0.6035 | 49.8% |
| Gradient boosting (with odds) | 0.9949 | 0.5931 | 51.4% |

Log loss by league:

| league | bookmaker | elo | elo+platt | dixon_coles | blend | gbm | gbm_odds |
|---|---|---|---|---|---|---|---|
| ALL | nan | 1.0084 | 1.0077 | 1.0109 | 1.0071 | 1.0088 | 0.9949 |
| AUT | nan | 1.0315 | 1.0285 | 1.0314 | 1.0294 | 1.0279 | 1.0244 |
| B1 | nan | 1.0037 | 1.0013 | 1.0054 | 1.0022 | 1.0035 | 0.9966 |
| D1 | nan | 0.9884 | 0.9900 | 0.9930 | 0.9890 | 0.9915 | 0.9769 |
| D2 | nan | 1.0487 | 1.0489 | 1.0549 | 1.0498 | 1.0500 | 1.0395 |
| DNK | nan | 1.0190 | 1.0188 | 1.0235 | 1.0193 | 1.0213 | 1.0118 |
| E0 | nan | 0.9884 | 0.9873 | 0.9869 | 0.9856 | 0.9916 | 0.9805 |
| E1 | nan | 1.0460 | 1.0460 | 1.0473 | 1.0450 | 1.0501 | 1.0358 |
| F1 | nan | 0.9990 | 0.9985 | 1.0029 | 0.9990 | 1.0008 | 0.9868 |
| F2 | 1.0439 | 1.0683 | 1.0674 | 1.0699 | 1.0664 | 1.0687 | 1.0444 |
| G1 | nan | 0.9463 | 0.9449 | 0.9497 | 0.9446 | 0.9424 | 0.9304 |
| I1 | nan | 0.9762 | 0.9765 | 0.9786 | 0.9739 | 0.9782 | 0.9617 |
| I2 | nan | 1.0612 | 1.0618 | 1.0650 | 1.0603 | 1.0611 | 1.0384 |
| N1 | nan | 0.9645 | 0.9605 | 0.9675 | 0.9624 | 0.9603 | 0.9564 |
| NOR | nan | 0.9834 | 0.9864 | 0.9803 | 0.9798 | 0.9863 | 0.9619 |
| P1 | nan | 0.9309 | 0.9283 | 0.9375 | 0.9277 | 0.9288 | 0.9193 |
| POL | 1.0428 | 1.0522 | 1.0510 | 1.0536 | 1.0516 | 1.0533 | 1.0479 |
| ROU | 1.0172 | 1.0382 | 1.0366 | 1.0408 | 1.0373 | 1.0382 | 1.0212 |
| SC0 | nan | 0.9717 | 0.9681 | 0.9708 | 0.9686 | 0.9638 | 0.9525 |
| SP1 | nan | 0.9682 | 0.9692 | 0.9741 | 0.9687 | 0.9696 | 0.9663 |
| SP2 | nan | 1.0447 | 1.0438 | 1.0471 | 1.0439 | 1.0452 | 1.0248 |
| SWZ | 1.0195 | 1.0362 | 1.0365 | 1.0348 | 1.0331 | 1.0317 | 1.0197 |
| T1 | nan | 0.9679 | 0.9674 | 0.9742 | 0.9673 | 0.9692 | 0.9435 |

Log loss by season:

| season | n | bookmaker | elo | elo+platt | dixon_coles | blend | gbm | gbm_odds |
|---|---|---|---|---|---|---|---|---|
| 2023-24 | 7090 | 0.9822 | 1.0015 | 1.0019 | 1.0059 | 1.0013 | 1.0034 | 0.9836 |
| 2024-25 | 6960 | 0.9901 | 1.0121 | 1.0102 | 1.0128 | 1.0098 | 1.0121 | 0.9933 |
| 2025-26 | 6929 | 0.9987 | 1.0182 | 1.0172 | 1.0199 | 1.0166 | 1.0176 | 1.0008 |
| 2026-27 | 2736 | nan | 0.9919 | 0.9924 | 0.9966 | 0.9912 | 0.9918 | 1.0135 |

Gap to the bookmaker (model minus bookmaker log loss; negative = model better), 95% CI from a bootstrap over weeks:

- Elo: +nan  [+0.0180, +0.0229]
- Elo + Platt calibration: +nan  [+0.0174, +0.0221]
- Dixon-Coles: +nan  [+0.0207, +0.0251]
- Elo + Dixon-Coles blend: +nan  [+0.0170, +0.0212]
- Gradient boosting (no odds): +nan  [+0.0184, +0.0230]
- Gradient boosting (with odds): +nan  [+0.0012, +0.0030]

By bookmaker odds source (the benchmark is weaker where Pinnacle closing odds are missing):

| odds source | n | bookmaker | Elo + Dixon-Coles blend | gap |
|---|---|---|---|---|
| avg_closing | 6604 | 0.9887 | 1.0079 | +0.0192 |
| pinnacle_closing | 16963 | 0.9878 | 1.0068 | +0.0190 |

Matches involving a newly promoted team:

| subset | n | bookmaker | Elo | Dixon-Coles | Elo + Dixon-Coles blend |
|---|---|---|---|---|---|
| others | 15716 | nan | 1.0051 | 1.0068 | 1.0040 |
| promoted team | 7999 | nan | 1.0148 | 1.0190 | 1.0131 |

## 3. Calibration on the test period

Expected calibration error (count-weighted |predicted - observed|, 10 bins):

| model | home | draw | away |
|---|---|---|---|
| Bookmaker (closing, margin removed) | nan | nan | nan |
| Dixon-Coles | 0.0068 | 0.0127 | 0.0110 |
| Elo | 0.0099 | 0.0038 | 0.0105 |
| Elo + Dixon-Coles blend | 0.0060 | 0.0044 | 0.0092 |

Reliability table, Elo + Dixon-Coles blend (bins with n >= 30):

| outcome | bin | n | mean predicted | observed |
|---|---|---|---|---|
| home | 0.0-0.1 | 238 | 0.081 | 0.097 |
| home | 0.1-0.2 | 1330 | 0.157 | 0.150 |
| home | 0.2-0.3 | 2859 | 0.257 | 0.264 |
| home | 0.3-0.4 | 5707 | 0.354 | 0.359 |
| home | 0.4-0.5 | 6356 | 0.448 | 0.449 |
| home | 0.5-0.6 | 3956 | 0.544 | 0.541 |
| home | 0.6-0.7 | 1920 | 0.642 | 0.659 |
| home | 0.7-0.8 | 902 | 0.747 | 0.776 |
| home | 0.8-0.9 | 419 | 0.838 | 0.845 |
| draw | 0.0-0.1 | 164 | 0.082 | 0.091 |
| draw | 0.1-0.2 | 2291 | 0.164 | 0.160 |
| draw | 0.2-0.3 | 18294 | 0.261 | 0.266 |
| draw | 0.3-0.4 | 2966 | 0.314 | 0.313 |
| away | 0.0-0.1 | 1048 | 0.070 | 0.052 |
| away | 0.1-0.2 | 3914 | 0.159 | 0.148 |
| away | 0.2-0.3 | 7642 | 0.252 | 0.251 |
| away | 0.3-0.4 | 5926 | 0.345 | 0.334 |
| away | 0.4-0.5 | 2816 | 0.443 | 0.431 |
| away | 0.5-0.6 | 1295 | 0.545 | 0.527 |
| away | 0.6-0.7 | 692 | 0.643 | 0.671 |
| away | 0.7-0.8 | 328 | 0.740 | 0.738 |
| away | 0.8-0.9 | 54 | 0.825 | 0.741 |

## 4. Goals markets (Dixon-Coles)

Calibration choice: fitted on 2020-21..2022-23 (exclusive), scored on 2022-23. Log loss:

| market | none | platt | isotonic | chosen |
|---|---|---|---|---|
| over_1_5 | 0.5685 | 0.5660 | 0.5668 | **platt** |
| over_2_5 | 0.6839 | 0.6812 | 0.6815 | **platt** |
| over_3_5 | 0.5827 | 0.5798 | 0.5801 | **platt** |
| btts | 0.6922 | 0.6887 | 0.6891 | **platt** |

Test period (23715 matches). Log loss (lower is better):

| market | baseline | model raw | model calibrated | bookmaker | calibration error raw -> calibrated |
|---|---|---|---|---|---|
| over_1_5 | 0.5432 | 0.5412 | 0.5387 | - | 0.0240 -> 0.0098 |
| over_2_5 | 0.6895 | 0.6851 | 0.6818 | 0.6713 | 0.0324 -> 0.0185 |
| over_3_5 | 0.6157 | 0.6111 | 0.6082 | - | 0.0245 -> 0.0152 |
| btts | 0.6892 | 0.6889 | 0.6857 | - | 0.0313 -> 0.0142 |

Over/under 2.5 vs bookmaker on 18397 matches: model 0.6821, bookmaker 0.6713, gap +0.0108 [+0.0089, +0.0126]

Calibrated: when the model gave at least X%, how often did it happen?

| market | side | min | n | avg predicted | happened |
|---|---|---|---|---|---|
| over_1_5 | over | 50% | 23715 | 75.5% | 76.5% |
| over_1_5 | over | 60% | 23690 | 75.5% | 76.5% |
| over_1_5 | over | 70% | 20338 | 76.9% | 77.6% |
| over_1_5 | over | 80% | 4576 | 82.6% | 83.5% |
| over_2_5 | over | 50% | 13131 | 56.4% | 58.2% |
| over_2_5 | over | 60% | 2640 | 63.8% | 66.2% |
| over_2_5 | over | 70% | 164 | 73.3% | 77.4% |
| over_2_5 | over | 80% | 8 | 81.0% | 87.5% |
| over_2_5 | under | 50% | 10584 | 55.1% | 53.3% |
| over_2_5 | under | 60% | 1244 | 62.5% | 57.8% |
| over_2_5 | under | 70% | 4 | 70.8% | 50.0% |
| over_3_5 | over | 50% | 127 | 53.8% | 50.4% |
| over_3_5 | over | 60% | 9 | 62.7% | 66.7% |
| over_3_5 | under | 50% | 23588 | 70.7% | 69.2% |
| over_3_5 | under | 60% | 22150 | 71.6% | 70.3% |
| over_3_5 | under | 70% | 13403 | 75.3% | 74.2% |
| over_3_5 | under | 80% | 1548 | 82.0% | 78.0% |
| btts | over | 50% | 17762 | 55.1% | 56.2% |
| btts | over | 60% | 1695 | 62.0% | 62.6% |
| btts | over | 70% | 8 | 72.3% | 50.0% |
| btts | under | 50% | 5953 | 52.7% | 50.4% |
| btts | under | 60% | 45 | 61.2% | 53.3% |

Production calibrators ({'over_1_5': 'platt', 'over_2_5': 'platt', 'over_3_5': 'platt', 'btts': 'platt'}) fitted on 44950 out-of-sample matches -> data/models/goals_calibration.json

## 5. Asian handicap (main line), test period

23715 matches. Home side, stake-weighted: predicted win/push/lose 43.3% / 13.6% / 43.1%, actual 43.4% / 14.1% / 42.5%.
Average profit per unit at our own fair odds: -0.001 (0 = calibrated; negative = we were too optimistic).

| our chance | bets | avg chance | won | push | lost | profit at fair odds |
|---|---|---|---|---|---|---|
| <45% | 106 | 44.6% | 27.4% | 28.3% | 44.3% | -0.105 |
| 45-50% | 23609 | 48.1% | 40.6% | 14.0% | 45.3% | -0.015 |
| 50-55% | 23609 | 51.9% | 45.3% | 14.0% | 40.6% | +0.013 |
| 55-60% | 105 | 55.3% | 43.8% | 28.6% | 27.6% | +0.077 |
| 60%+ | 1 | 62.4% | 100.0% | 0.0% | 0.0% | +0.603 |

Against bookmaker closing AH odds, at the bookmaker's own line (17167 matches, pushes excluded). Log loss, lower is better:

| odds source | n | ours | bookmaker | gap |
|---|---|---|---|---|
| avg_closing | 4661 | 0.7122 | 0.6924 | +0.0198 |
| b365_closing | 1 | 1.0260 | 0.6545 | +0.3715 |
| pinnacle_closing | 12505 | 0.7107 | 0.6922 | +0.0184 |
| ALL | 17167 | 0.7111 | 0.6923 | +0.0188 [+0.0162, +0.0215] |

Backing our side whenever our fair odds beat the closing price (any edge): 14158 bets, avg odds 1.94, profit -522.8 units, ROI -3.7%

Backing our side whenever our fair odds beat the closing price (edge 5%+): 10223 bets, avg odds 1.95, profit -463.4 units, ROI -4.5%

## 6. Half-time result (check of the early-result method), test period

First-half share of goals, fitted before the test period: 0.4448. 18392 matches with half-time scores.
Log loss: model 1.0456 vs league-average baseline 1.0808; accuracy 44.7% vs 40.6%.
Half-time draws: predicted 41.3%, happened 40.6%.

| predicted HT draw | n | avg predicted | happened |
|---|---|---|---|
| 0.2-0.3 | 377 | 27.2% | 26.8% |
| 0.3-0.4 | 6346 | 36.9% | 36.3% |
| 0.4-0.5 | 11184 | 43.9% | 43.1% |
| 0.5-0.6 | 479 | 51.6% | 50.3% |

## 7. Derived markets (one consistent scoreline grid), test period

Baseline = each league's outcome frequencies in earlier seasons. Log loss, lower is better.

| market | n | model | baseline | gap | calibration error |
|---|---|---|---|---|---|
| Result & both teams score | 23715 | 1.6643 | 1.7355 | -0.0712 | 0.3 pts |
| Result & over/under 2.5 | 23715 | 1.6476 | 1.7186 | -0.0710 | 0.4 pts |
| Home team over/under 0.5 | 23715 | 0.5061 | 0.5303 | -0.0241 | 1.6 pts |
| Home team over/under 1.5 | 23715 | 0.6540 | 0.6872 | -0.0332 | 1.0 pts |
| Away team over/under 0.5 | 23715 | 0.5902 | 0.6108 | -0.0206 | 0.9 pts |
| Away team over/under 1.5 | 23715 | 0.6200 | 0.6475 | -0.0274 | 1.1 pts |
| Exact total goals | 23715 | 1.7187 | 1.7292 | -0.0105 | 0.3 pts |
| Odd/even goals | 23715 | 0.6932 | 0.6933 | -0.0001 | 0.7 pts |
| Half-time result | 18392 | 1.0442 | 1.0808 | -0.0366 | 0.3 pts |
| Half-time/full-time | 18392 | 1.8930 | 1.9683 | -0.0753 | 0.4 pts |
| 1st half over/under 0.5 | 18392 | 0.5971 | 0.6005 | -0.0033 | 1.7 pts |
| 1st half over/under 1.5 | 18392 | 0.6421 | 0.6463 | -0.0042 | 1.7 pts |
| Highest-scoring half | 18392 | 1.0716 | 1.0724 | -0.0009 | 0.5 pts |
| Home win to nil | 23715 | 0.5158 | 0.5416 | -0.0259 | 0.4 pts |
| Away win to nil | 23715 | 0.4052 | 0.4308 | -0.0256 | 1.0 pts |
