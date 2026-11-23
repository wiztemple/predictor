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

## 2. Test period: 2023-24, 2024-25, 2025-26, 2026-27 (23511 matches)

Overall (lower log loss / Brier is better):

| model | log loss | Brier | accuracy |
|---|---|---|---|
| Bookmaker (closing, margin removed) | nan | nan | 51.6% |
| Elo | 1.0085 | 0.6033 | 49.7% |
| Elo + Platt calibration | 1.0078 | 0.6030 | 49.8% |
| Dixon-Coles | 1.0110 | 0.6050 | 49.9% |
| Elo + Dixon-Coles blend **(production)** | 1.0072 | 0.6025 | 50.0% |
| Gradient boosting (no odds) | 1.0088 | 0.6035 | 49.7% |
| Gradient boosting (with odds) | 0.9944 | 0.5929 | 51.4% |

Log loss by league:

| league | bookmaker | elo | elo+platt | dixon_coles | blend | gbm | gbm_odds |
|---|---|---|---|---|---|---|---|
| ALL | nan | 1.0085 | 1.0078 | 1.0110 | 1.0072 | 1.0088 | 0.9944 |
| AUT | nan | 1.0307 | 1.0275 | 1.0301 | 1.0283 | 1.0266 | 1.0151 |
| B1 | nan | 1.0016 | 0.9993 | 1.0033 | 1.0001 | 1.0012 | 0.9955 |
| D1 | nan | 0.9861 | 0.9879 | 0.9901 | 0.9864 | 0.9890 | 0.9732 |
| D2 | nan | 1.0498 | 1.0500 | 1.0561 | 1.0510 | 1.0513 | 1.0451 |
| DNK | nan | 1.0199 | 1.0195 | 1.0233 | 1.0197 | 1.0218 | 1.0037 |
| E0 | nan | 0.9873 | 0.9862 | 0.9861 | 0.9846 | 0.9904 | 0.9699 |
| E1 | nan | 1.0463 | 1.0464 | 1.0474 | 1.0452 | 1.0504 | 1.0362 |
| F1 | nan | 1.0004 | 0.9998 | 1.0043 | 1.0004 | 1.0026 | 0.9935 |
| F2 | nan | 1.0686 | 1.0677 | 1.0703 | 1.0667 | 1.0691 | 1.0449 |
| G1 | nan | 0.9476 | 0.9460 | 0.9504 | 0.9456 | 0.9437 | 0.9268 |
| I1 | nan | 0.9766 | 0.9771 | 0.9793 | 0.9745 | 0.9787 | 0.9641 |
| I2 | nan | 1.0613 | 1.0622 | 1.0654 | 1.0605 | 1.0618 | 1.0369 |
| N1 | nan | 0.9644 | 0.9604 | 0.9662 | 0.9617 | 0.9593 | 0.9562 |
| NOR | nan | 0.9861 | 0.9891 | 0.9827 | 0.9823 | 0.9888 | 0.9764 |
| P1 | 0.9100 | 0.9297 | 0.9270 | 0.9364 | 0.9265 | 0.9274 | 0.9112 |
| POL | 1.0421 | 1.0523 | 1.0511 | 1.0537 | 1.0517 | 1.0533 | 1.0470 |
| ROU | 1.0167 | 1.0383 | 1.0365 | 1.0405 | 1.0372 | 1.0379 | 1.0203 |
| SC0 | nan | 0.9724 | 0.9689 | 0.9722 | 0.9697 | 0.9647 | 0.9625 |
| SP1 | nan | 0.9656 | 0.9665 | 0.9719 | 0.9663 | 0.9673 | 0.9538 |
| SP2 | nan | 1.0462 | 1.0453 | 1.0486 | 1.0453 | 1.0467 | 1.0308 |
| SWZ | 1.0206 | 1.0372 | 1.0375 | 1.0355 | 1.0340 | 1.0330 | 1.0210 |
| T1 | nan | 0.9692 | 0.9685 | 0.9757 | 0.9687 | 0.9706 | 0.9430 |

Log loss by season:

| season | n | bookmaker | elo | elo+platt | dixon_coles | blend | gbm | gbm_odds |
|---|---|---|---|---|---|---|---|---|
| 2023-24 | 7090 | 0.9822 | 1.0015 | 1.0019 | 1.0059 | 1.0013 | 1.0034 | 0.9837 |
| 2024-25 | 6960 | 0.9901 | 1.0121 | 1.0102 | 1.0128 | 1.0098 | 1.0121 | 0.9933 |
| 2025-26 | 6929 | 0.9987 | 1.0182 | 1.0172 | 1.0199 | 1.0166 | 1.0176 | 1.0008 |
| 2026-27 | 2532 | nan | 0.9914 | 0.9919 | 0.9956 | 0.9904 | 0.9909 | 1.0096 |

Gap to the bookmaker (model minus bookmaker log loss; negative = model better), 95% CI from a bootstrap over weeks:

- Elo: +nan  [+0.0181, +0.0229]
- Elo + Platt calibration: +nan  [+0.0175, +0.0221]
- Dixon-Coles: +nan  [+0.0205, +0.0251]
- Elo + Dixon-Coles blend: +nan  [+0.0170, +0.0212]
- Gradient boosting (no odds): +nan  [+0.0185, +0.0232]
- Gradient boosting (with odds): +nan  [+0.0012, +0.0030]

By bookmaker odds source (the benchmark is weaker where Pinnacle closing odds are missing):

| odds source | n | bookmaker | Elo + Dixon-Coles blend | gap |
|---|---|---|---|---|
| avg_closing | 6398 | 0.9895 | 1.0087 | +0.0192 |
| pinnacle_closing | 16963 | 0.9878 | 1.0068 | +0.0190 |

Matches involving a newly promoted team:

| subset | n | bookmaker | Elo | Dixon-Coles | Elo + Dixon-Coles blend |
|---|---|---|---|---|---|
| others | 15587 | nan | 1.0053 | 1.0069 | 1.0042 |
| promoted team | 7924 | nan | 1.0147 | 1.0190 | 1.0130 |

## 3. Calibration on the test period

Expected calibration error (count-weighted |predicted - observed|, 10 bins):

| model | home | draw | away |
|---|---|---|---|
| Bookmaker (closing, margin removed) | nan | nan | nan |
| Dixon-Coles | 0.0071 | 0.0129 | 0.0114 |
| Elo | 0.0101 | 0.0036 | 0.0106 |
| Elo + Dixon-Coles blend | 0.0061 | 0.0047 | 0.0095 |

Reliability table, Elo + Dixon-Coles blend (bins with n >= 30):

| outcome | bin | n | mean predicted | observed |
|---|---|---|---|---|
| home | 0.0-0.1 | 237 | 0.081 | 0.097 |
| home | 0.1-0.2 | 1321 | 0.157 | 0.150 |
| home | 0.2-0.3 | 2829 | 0.257 | 0.265 |
| home | 0.3-0.4 | 5656 | 0.354 | 0.360 |
| home | 0.4-0.5 | 6303 | 0.448 | 0.448 |
| home | 0.5-0.6 | 3917 | 0.544 | 0.541 |
| home | 0.6-0.7 | 1908 | 0.642 | 0.659 |
| home | 0.7-0.8 | 897 | 0.747 | 0.776 |
| home | 0.8-0.9 | 415 | 0.839 | 0.843 |
| draw | 0.0-0.1 | 164 | 0.082 | 0.091 |
| draw | 0.1-0.2 | 2275 | 0.164 | 0.160 |
| draw | 0.2-0.3 | 18128 | 0.261 | 0.266 |
| draw | 0.3-0.4 | 2944 | 0.314 | 0.313 |
| away | 0.0-0.1 | 1041 | 0.070 | 0.051 |
| away | 0.1-0.2 | 3886 | 0.159 | 0.148 |
| away | 0.2-0.3 | 7576 | 0.252 | 0.251 |
| away | 0.3-0.4 | 5870 | 0.345 | 0.334 |
| away | 0.4-0.5 | 2789 | 0.443 | 0.429 |
| away | 0.5-0.6 | 1279 | 0.545 | 0.527 |
| away | 0.6-0.7 | 690 | 0.643 | 0.671 |
| away | 0.7-0.8 | 326 | 0.740 | 0.739 |
| away | 0.8-0.9 | 54 | 0.825 | 0.741 |

## 4. Goals markets (Dixon-Coles)

Calibration choice: fitted on 2020-21..2022-23 (exclusive), scored on 2022-23. Log loss:

| market | none | platt | isotonic | chosen |
|---|---|---|---|---|
| over_1_5 | 0.5685 | 0.5660 | 0.5668 | **platt** |
| over_2_5 | 0.6839 | 0.6812 | 0.6815 | **platt** |
| over_3_5 | 0.5827 | 0.5798 | 0.5801 | **platt** |
| btts | 0.6922 | 0.6887 | 0.6891 | **platt** |

Test period (23511 matches). Log loss (lower is better):

| market | baseline | model raw | model calibrated | bookmaker | calibration error raw -> calibrated |
|---|---|---|---|---|---|
| over_1_5 | 0.5435 | 0.5414 | 0.5389 | - | 0.0239 -> 0.0098 |
| over_2_5 | 0.6896 | 0.6851 | 0.6819 | 0.6716 | 0.0319 -> 0.0180 |
| over_3_5 | 0.6149 | 0.6104 | 0.6075 | - | 0.0241 -> 0.0146 |
| btts | 0.6893 | 0.6890 | 0.6857 | - | 0.0312 -> 0.0143 |

Over/under 2.5 vs bookmaker on 18234 matches: model 0.6821, bookmaker 0.6716, gap +0.0106 [+0.0087, +0.0123]

Calibrated: when the model gave at least X%, how often did it happen?

| market | side | min | n | avg predicted | happened |
|---|---|---|---|---|---|
| over_1_5 | over | 50% | 23511 | 75.5% | 76.5% |
| over_1_5 | over | 60% | 23487 | 75.5% | 76.5% |
| over_1_5 | over | 70% | 20150 | 76.8% | 77.6% |
| over_1_5 | over | 80% | 4515 | 82.6% | 83.6% |
| over_2_5 | over | 50% | 12989 | 56.3% | 58.2% |
| over_2_5 | over | 60% | 2605 | 63.8% | 66.2% |
| over_2_5 | over | 70% | 160 | 73.3% | 76.9% |
| over_2_5 | over | 80% | 8 | 81.0% | 87.5% |
| over_2_5 | under | 50% | 10522 | 55.1% | 53.4% |
| over_2_5 | under | 60% | 1241 | 62.5% | 57.9% |
| over_2_5 | under | 70% | 4 | 70.8% | 50.0% |
| over_3_5 | over | 50% | 125 | 53.8% | 49.6% |
| over_3_5 | over | 60% | 9 | 62.7% | 66.7% |
| over_3_5 | under | 50% | 23386 | 70.8% | 69.3% |
| over_3_5 | under | 60% | 21966 | 71.7% | 70.4% |
| over_3_5 | under | 70% | 13319 | 75.3% | 74.3% |
| over_3_5 | under | 80% | 1543 | 82.0% | 78.1% |
| btts | over | 50% | 17581 | 55.1% | 56.2% |
| btts | over | 60% | 1663 | 62.0% | 62.5% |
| btts | over | 70% | 7 | 72.3% | 42.9% |
| btts | under | 50% | 5930 | 52.7% | 50.3% |
| btts | under | 60% | 45 | 61.2% | 53.3% |

Production calibrators ({'over_1_5': 'platt', 'over_2_5': 'platt', 'over_3_5': 'platt', 'btts': 'platt'}) fitted on 44746 out-of-sample matches -> data/models/goals_calibration.json

## 5. Asian handicap (main line), test period

23511 matches. Home side, stake-weighted: predicted win/push/lose 43.3% / 13.6% / 43.1%, actual 43.4% / 14.1% / 42.5%.
Average profit per unit at our own fair odds: -0.001 (0 = calibrated; negative = we were too optimistic).

| our chance | bets | avg chance | won | push | lost | profit at fair odds |
|---|---|---|---|---|---|---|
| <45% | 105 | 44.6% | 26.7% | 28.6% | 44.8% | -0.117 |
| 45-50% | 23406 | 48.1% | 40.6% | 14.0% | 45.3% | -0.015 |
| 50-55% | 23406 | 51.9% | 45.3% | 14.0% | 40.6% | +0.013 |
| 55-60% | 104 | 55.3% | 44.2% | 28.8% | 26.9% | +0.087 |
| 60%+ | 1 | 62.4% | 100.0% | 0.0% | 0.0% | +0.603 |

Against bookmaker closing AH odds, at the bookmaker's own line (17015 matches, pushes excluded). Log loss, lower is better:

| odds source | n | ours | bookmaker | gap |
|---|---|---|---|---|
| avg_closing | 4509 | 0.7122 | 0.6925 | +0.0197 |
| b365_closing | 1 | 1.0260 | 0.6545 | +0.3715 |
| pinnacle_closing | 12505 | 0.7107 | 0.6922 | +0.0184 |
| ALL | 17015 | 0.7111 | 0.6923 | +0.0188 [+0.0162, +0.0215] |

Backing our side whenever our fair odds beat the closing price (any edge): 14046 bets, avg odds 1.94, profit -518.6 units, ROI -3.7%

Backing our side whenever our fair odds beat the closing price (edge 5%+): 10146 bets, avg odds 1.95, profit -456.6 units, ROI -4.5%

## 6. Half-time result (check of the early-result method), test period

First-half share of goals, fitted before the test period: 0.4448. 18229 matches with half-time scores.
Log loss: model 1.0453 vs league-average baseline 1.0806; accuracy 44.7% vs 40.6%.
Half-time draws: predicted 41.4%, happened 40.6%.

| predicted HT draw | n | avg predicted | happened |
|---|---|---|---|
| 0.2-0.3 | 370 | 27.2% | 26.8% |
| 0.3-0.4 | 6278 | 36.9% | 36.3% |
| 0.4-0.5 | 11096 | 43.9% | 43.0% |
| 0.5-0.6 | 479 | 51.6% | 50.3% |

## 7. Derived markets (one consistent scoreline grid), test period

Baseline = each league's outcome frequencies in earlier seasons. Log loss, lower is better.

| market | n | model | baseline | gap | calibration error |
|---|---|---|---|---|---|
| Result & both teams score | 23511 | 1.6642 | 1.7354 | -0.0712 | 0.3 pts |
| Result & over/under 2.5 | 23511 | 1.6479 | 1.7188 | -0.0709 | 0.4 pts |
| Home team over/under 0.5 | 23511 | 0.5061 | 0.5303 | -0.0242 | 1.6 pts |
| Home team over/under 1.5 | 23511 | 0.6539 | 0.6872 | -0.0333 | 1.0 pts |
| Away team over/under 0.5 | 23511 | 0.5901 | 0.6107 | -0.0206 | 0.9 pts |
| Away team over/under 1.5 | 23511 | 0.6198 | 0.6472 | -0.0274 | 1.1 pts |
| Exact total goals | 23511 | 1.7182 | 1.7289 | -0.0106 | 0.3 pts |
| Odd/even goals | 23511 | 0.6932 | 0.6933 | -0.0001 | 0.7 pts |
| Half-time result | 18229 | 1.0439 | 1.0806 | -0.0367 | 0.3 pts |
| Half-time/full-time | 18229 | 1.8934 | 1.9684 | -0.0750 | 0.4 pts |
| 1st half over/under 0.5 | 18229 | 0.5974 | 0.6007 | -0.0033 | 1.7 pts |
| 1st half over/under 1.5 | 18229 | 0.6418 | 0.6460 | -0.0043 | 1.7 pts |
| Highest-scoring half | 18229 | 1.0715 | 1.0724 | -0.0009 | 0.5 pts |
| Home win to nil | 23511 | 0.5159 | 0.5417 | -0.0257 | 0.4 pts |
| Away win to nil | 23511 | 0.4052 | 0.4309 | -0.0257 | 1.0 pts |
