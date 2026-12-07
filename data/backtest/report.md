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

## 2. Test period: 2023-24, 2024-25, 2025-26, 2026-27 (23913 matches)

Overall (lower log loss / Brier is better):

| model | log loss | Brier | accuracy |
|---|---|---|---|
| Bookmaker (closing, margin removed) | nan | nan | 51.6% |
| Elo | 1.0084 | 0.6033 | 49.7% |
| Elo + Platt calibration | 1.0078 | 0.6030 | 49.8% |
| Dixon-Coles | 1.0111 | 0.6050 | 49.9% |
| Elo + Dixon-Coles blend **(production)** | 1.0072 | 0.6025 | 50.0% |
| Gradient boosting (no odds) | 1.0089 | 0.6035 | 49.8% |
| Gradient boosting (with odds) | 0.9905 | 0.5909 | 51.4% |

Log loss by league:

| league | bookmaker | elo | elo+platt | dixon_coles | blend | gbm | gbm_odds |
|---|---|---|---|---|---|---|---|
| ALL | nan | 1.0084 | 1.0078 | 1.0111 | 1.0072 | 1.0089 | 0.9905 |
| AUT | nan | 1.0307 | 1.0277 | 1.0307 | 1.0286 | 1.0276 | 1.0104 |
| B1 | 0.9845 | 1.0037 | 1.0013 | 1.0054 | 1.0022 | 1.0035 | 0.9888 |
| D1 | nan | 0.9875 | 0.9890 | 0.9922 | 0.9881 | 0.9906 | 0.9702 |
| D2 | nan | 1.0488 | 1.0490 | 1.0552 | 1.0500 | 1.0501 | 1.0384 |
| DNK | nan | 1.0210 | 1.0205 | 1.0252 | 1.0212 | 1.0234 | 1.0036 |
| E0 | nan | 0.9897 | 0.9883 | 0.9875 | 0.9865 | 0.9930 | 0.9718 |
| E1 | nan | 1.0465 | 1.0464 | 1.0477 | 1.0454 | 1.0508 | 1.0336 |
| F1 | nan | 0.9992 | 0.9989 | 1.0031 | 0.9992 | 1.0011 | 0.9828 |
| F2 | nan | 1.0687 | 1.0678 | 1.0704 | 1.0668 | 1.0692 | 1.0450 |
| G1 | nan | 0.9448 | 0.9434 | 0.9482 | 0.9431 | 0.9411 | 0.9216 |
| I1 | nan | 0.9783 | 0.9783 | 0.9803 | 0.9758 | 0.9799 | 0.9589 |
| I2 | nan | 1.0608 | 1.0616 | 1.0653 | 1.0602 | 1.0612 | 1.0357 |
| N1 | nan | 0.9657 | 0.9615 | 0.9690 | 0.9638 | 0.9610 | 0.9460 |
| NOR | nan | 0.9824 | 0.9854 | 0.9796 | 0.9789 | 0.9855 | 0.9639 |
| P1 | nan | 0.9303 | 0.9276 | 0.9373 | 0.9273 | 0.9282 | 0.9135 |
| POL | 1.0423 | 1.0520 | 1.0509 | 1.0534 | 1.0514 | 1.0528 | 1.0471 |
| ROU | 1.0166 | 1.0381 | 1.0364 | 1.0403 | 1.0370 | 1.0379 | 1.0204 |
| SC0 | nan | 0.9698 | 0.9666 | 0.9693 | 0.9670 | 0.9625 | 0.9509 |
| SP1 | nan | 0.9679 | 0.9690 | 0.9735 | 0.9683 | 0.9690 | 0.9524 |
| SP2 | nan | 1.0447 | 1.0439 | 1.0470 | 1.0438 | 1.0451 | 1.0246 |
| SWZ | 1.0215 | 1.0378 | 1.0379 | 1.0368 | 1.0349 | 1.0333 | 1.0218 |
| T1 | nan | 0.9672 | 0.9667 | 0.9742 | 0.9669 | 0.9690 | 0.9378 |

Log loss by season:

| season | n | bookmaker | elo | elo+platt | dixon_coles | blend | gbm | gbm_odds |
|---|---|---|---|---|---|---|---|---|
| 2023-24 | 7090 | 0.9822 | 1.0015 | 1.0019 | 1.0059 | 1.0013 | 1.0034 | 0.9836 |
| 2024-25 | 6960 | 0.9901 | 1.0121 | 1.0102 | 1.0128 | 1.0098 | 1.0121 | 0.9933 |
| 2025-26 | 6929 | 0.9987 | 1.0182 | 1.0172 | 1.0199 | 1.0166 | 1.0176 | 1.0008 |
| 2026-27 | 2934 | nan | 0.9934 | 0.9937 | 0.9984 | 0.9930 | 0.9937 | 0.9761 |

Gap to the bookmaker (model minus bookmaker log loss; negative = model better), 95% CI from a bootstrap over weeks:

- Elo: +nan  [+0.0181, +0.0226]
- Elo + Platt calibration: +nan  [+0.0174, +0.0220]
- Dixon-Coles: +nan  [+0.0206, +0.0251]
- Elo + Dixon-Coles blend: +nan  [+0.0170, +0.0211]
- Gradient boosting (no odds): +nan  [+0.0185, +0.0230]
- Gradient boosting (with odds): +nan  [+0.0012, +0.0030]

By bookmaker odds source (the benchmark is weaker where Pinnacle closing odds are missing):

| odds source | n | bookmaker | Elo + Dixon-Coles blend | gap |
|---|---|---|---|---|
| avg_closing | 6804 | 0.9882 | 1.0075 | +0.0193 |
| pinnacle_closing | 16963 | 0.9878 | 1.0068 | +0.0190 |

Matches involving a newly promoted team:

| subset | n | bookmaker | Elo | Dixon-Coles | Elo + Dixon-Coles blend |
|---|---|---|---|---|---|
| others | 15853 | nan | 1.0052 | 1.0070 | 1.0041 |
| promoted team | 8060 | nan | 1.0149 | 1.0191 | 1.0132 |

## 3. Calibration on the test period

Expected calibration error (count-weighted |predicted - observed|, 10 bins):

| model | home | draw | away |
|---|---|---|---|
| Bookmaker (closing, margin removed) | nan | nan | nan |
| Dixon-Coles | 0.0069 | 0.0134 | 0.0113 |
| Elo | 0.0097 | 0.0032 | 0.0107 |
| Elo + Dixon-Coles blend | 0.0062 | 0.0050 | 0.0095 |

Reliability table, Elo + Dixon-Coles blend (bins with n >= 30):

| outcome | bin | n | mean predicted | observed |
|---|---|---|---|---|
| home | 0.0-0.1 | 240 | 0.081 | 0.100 |
| home | 0.1-0.2 | 1347 | 0.158 | 0.149 |
| home | 0.2-0.3 | 2875 | 0.257 | 0.264 |
| home | 0.3-0.4 | 5742 | 0.354 | 0.359 |
| home | 0.4-0.5 | 6414 | 0.448 | 0.448 |
| home | 0.5-0.6 | 3991 | 0.544 | 0.541 |
| home | 0.6-0.7 | 1942 | 0.642 | 0.659 |
| home | 0.7-0.8 | 911 | 0.747 | 0.777 |
| home | 0.8-0.9 | 423 | 0.839 | 0.846 |
| draw | 0.0-0.1 | 165 | 0.082 | 0.091 |
| draw | 0.1-0.2 | 2314 | 0.164 | 0.159 |
| draw | 0.2-0.3 | 18455 | 0.261 | 0.267 |
| draw | 0.3-0.4 | 2979 | 0.314 | 0.313 |
| away | 0.0-0.1 | 1055 | 0.070 | 0.051 |
| away | 0.1-0.2 | 3956 | 0.159 | 0.148 |
| away | 0.2-0.3 | 7707 | 0.252 | 0.251 |
| away | 0.3-0.4 | 5965 | 0.345 | 0.333 |
| away | 0.4-0.5 | 2838 | 0.443 | 0.430 |
| away | 0.5-0.6 | 1309 | 0.545 | 0.526 |
| away | 0.6-0.7 | 698 | 0.644 | 0.669 |
| away | 0.7-0.8 | 331 | 0.740 | 0.737 |
| away | 0.8-0.9 | 54 | 0.825 | 0.741 |

## 4. Goals markets (Dixon-Coles)

Calibration choice: fitted on 2020-21..2022-23 (exclusive), scored on 2022-23. Log loss:

| market | none | platt | isotonic | chosen |
|---|---|---|---|---|
| over_1_5 | 0.5685 | 0.5660 | 0.5668 | **platt** |
| over_2_5 | 0.6839 | 0.6812 | 0.6815 | **platt** |
| over_3_5 | 0.5827 | 0.5798 | 0.5801 | **platt** |
| btts | 0.6922 | 0.6887 | 0.6891 | **platt** |

Test period (23913 matches). Log loss (lower is better):

| market | baseline | model raw | model calibrated | bookmaker | calibration error raw -> calibrated |
|---|---|---|---|---|---|
| over_1_5 | 0.5430 | 0.5409 | 0.5384 | - | 0.0238 -> 0.0099 |
| over_2_5 | 0.6894 | 0.6849 | 0.6817 | 0.6711 | 0.0319 -> 0.0184 |
| over_3_5 | 0.6159 | 0.6113 | 0.6084 | - | 0.0244 -> 0.0151 |
| btts | 0.6892 | 0.6887 | 0.6856 | - | 0.0312 -> 0.0142 |

Over/under 2.5 vs bookmaker on 18554 matches: model 0.6820, bookmaker 0.6711, gap +0.0110 [+0.0091, +0.0128]

Calibrated: when the model gave at least X%, how often did it happen?

| market | side | min | n | avg predicted | happened |
|---|---|---|---|---|---|
| over_1_5 | over | 50% | 23913 | 75.5% | 76.5% |
| over_1_5 | over | 60% | 23887 | 75.5% | 76.5% |
| over_1_5 | over | 70% | 20526 | 76.9% | 77.6% |
| over_1_5 | over | 80% | 4640 | 82.6% | 83.6% |
| over_2_5 | over | 50% | 13273 | 56.4% | 58.2% |
| over_2_5 | over | 60% | 2684 | 63.8% | 66.4% |
| over_2_5 | over | 70% | 169 | 73.3% | 77.5% |
| over_2_5 | over | 80% | 8 | 81.0% | 87.5% |
| over_2_5 | under | 50% | 10640 | 55.1% | 53.3% |
| over_2_5 | under | 60% | 1249 | 62.5% | 57.8% |
| over_2_5 | under | 70% | 4 | 70.8% | 50.0% |
| over_3_5 | over | 50% | 132 | 53.8% | 51.5% |
| over_3_5 | over | 60% | 9 | 62.7% | 66.7% |
| over_3_5 | under | 50% | 23781 | 70.7% | 69.2% |
| over_3_5 | under | 60% | 22318 | 71.6% | 70.3% |
| over_3_5 | under | 70% | 13485 | 75.3% | 74.2% |
| over_3_5 | under | 80% | 1553 | 82.1% | 78.0% |
| btts | over | 50% | 17937 | 55.1% | 56.2% |
| btts | over | 60% | 1728 | 62.0% | 62.8% |
| btts | over | 70% | 8 | 72.3% | 50.0% |
| btts | under | 50% | 5976 | 52.7% | 50.4% |
| btts | under | 60% | 45 | 61.2% | 53.3% |

Production calibrators ({'over_1_5': 'platt', 'over_2_5': 'platt', 'over_3_5': 'platt', 'btts': 'platt'}) fitted on 45148 out-of-sample matches -> data/models/goals_calibration.json

## 5. Asian handicap (main line), test period

23913 matches. Home side, stake-weighted: predicted win/push/lose 43.3% / 13.6% / 43.1%, actual 43.4% / 14.1% / 42.5%.
Average profit per unit at our own fair odds: -0.001 (0 = calibrated; negative = we were too optimistic).

| our chance | bets | avg chance | won | push | lost | profit at fair odds |
|---|---|---|---|---|---|---|
| <45% | 107 | 44.6% | 27.1% | 28.0% | 44.9% | -0.113 |
| 45-50% | 23806 | 48.1% | 40.6% | 14.0% | 45.4% | -0.016 |
| 50-55% | 23806 | 51.9% | 45.4% | 14.0% | 40.6% | +0.014 |
| 55-60% | 106 | 55.3% | 44.3% | 28.3% | 27.4% | +0.084 |
| 60%+ | 1 | 62.4% | 100.0% | 0.0% | 0.0% | +0.603 |

Against bookmaker closing AH odds, at the bookmaker's own line (17316 matches, pushes excluded). Log loss, lower is better:

| odds source | n | ours | bookmaker | gap |
|---|---|---|---|---|
| avg_closing | 4810 | 0.7122 | 0.6924 | +0.0198 |
| b365_closing | 1 | 1.0260 | 0.6545 | +0.3715 |
| pinnacle_closing | 12505 | 0.7107 | 0.6922 | +0.0184 |
| ALL | 17316 | 0.7111 | 0.6923 | +0.0188 [+0.0162, +0.0215] |

Backing our side whenever our fair odds beat the closing price (any edge): 14255 bets, avg odds 1.94, profit -525.3 units, ROI -3.7%

Backing our side whenever our fair odds beat the closing price (edge 5%+): 10292 bets, avg odds 1.95, profit -465.8 units, ROI -4.5%

## 6. Half-time result (check of the early-result method), test period

First-half share of goals, fitted before the test period: 0.4448. 18549 matches with half-time scores.
Log loss: model 1.0455 vs league-average baseline 1.0807; accuracy 44.7% vs 40.6%.
Half-time draws: predicted 41.3%, happened 40.6%.

| predicted HT draw | n | avg predicted | happened |
|---|---|---|---|
| 0.2-0.3 | 380 | 27.2% | 26.8% |
| 0.3-0.4 | 6420 | 36.9% | 36.3% |
| 0.4-0.5 | 11261 | 43.9% | 43.1% |
| 0.5-0.6 | 482 | 51.6% | 50.4% |

## 7. Derived markets (one consistent scoreline grid), test period

Baseline = each league's outcome frequencies in earlier seasons. Log loss, lower is better.

| market | n | model | baseline | gap | calibration error |
|---|---|---|---|---|---|
| Result & both teams score | 23913 | 1.6643 | 1.7355 | -0.0712 | 0.3 pts |
| Result & over/under 2.5 | 23913 | 1.6477 | 1.7187 | -0.0710 | 0.4 pts |
| Home team over/under 0.5 | 23913 | 0.5062 | 0.5303 | -0.0240 | 1.6 pts |
| Home team over/under 1.5 | 23913 | 0.6540 | 0.6874 | -0.0333 | 1.0 pts |
| Away team over/under 0.5 | 23913 | 0.5901 | 0.6106 | -0.0205 | 0.9 pts |
| Away team over/under 1.5 | 23913 | 0.6200 | 0.6475 | -0.0274 | 1.1 pts |
| Exact total goals | 23913 | 1.7187 | 1.7294 | -0.0107 | 0.3 pts |
| Odd/even goals | 23913 | 0.6932 | 0.6933 | -0.0001 | 0.7 pts |
| Half-time result | 18549 | 1.0441 | 1.0807 | -0.0366 | 0.3 pts |
| Half-time/full-time | 18549 | 1.8922 | 1.9678 | -0.0756 | 0.4 pts |
| 1st half over/under 0.5 | 18549 | 0.5970 | 0.6004 | -0.0033 | 1.7 pts |
| 1st half over/under 1.5 | 18549 | 0.6422 | 0.6463 | -0.0041 | 1.7 pts |
| Highest-scoring half | 18549 | 1.0714 | 1.0723 | -0.0009 | 0.5 pts |
| Home win to nil | 23913 | 0.5156 | 0.5413 | -0.0257 | 0.4 pts |
| Away win to nil | 23913 | 0.4052 | 0.4306 | -0.0254 | 1.0 pts |
