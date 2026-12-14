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

## 2. Test period: 2023-24, 2024-25, 2025-26, 2026-27 (24124 matches)

Overall (lower log loss / Brier is better):

| model | log loss | Brier | accuracy |
|---|---|---|---|
| Bookmaker (closing, margin removed) | nan | nan | 51.6% |
| Elo | 1.0085 | 0.6034 | 49.6% |
| Elo + Platt calibration | 1.0078 | 0.6030 | 49.7% |
| Dixon-Coles | 1.0111 | 0.6050 | 49.9% |
| Elo + Dixon-Coles blend **(production)** | 1.0072 | 0.6026 | 50.0% |
| Gradient boosting (no odds) | 1.0088 | 0.6035 | 49.7% |
| Gradient boosting (with odds) | 0.9908 | 0.5911 | 51.4% |

Log loss by league:

| league | bookmaker | elo | elo+platt | dixon_coles | blend | gbm | gbm_odds |
|---|---|---|---|---|---|---|---|
| ALL | nan | 1.0085 | 1.0078 | 1.0111 | 1.0072 | 1.0088 | 0.9908 |
| AUT | nan | 1.0292 | 1.0265 | 1.0293 | 1.0272 | 1.0258 | 1.0104 |
| B1 | nan | 1.0041 | 1.0016 | 1.0055 | 1.0024 | 1.0038 | 0.9898 |
| D1 | nan | 0.9886 | 0.9900 | 0.9935 | 0.9893 | 0.9913 | 0.9690 |
| D2 | nan | 1.0490 | 1.0491 | 1.0549 | 1.0500 | 1.0499 | 1.0388 |
| DNK | 1.0002 | 1.0203 | 1.0198 | 1.0245 | 1.0205 | 1.0225 | 1.0036 |
| E0 | nan | 0.9896 | 0.9883 | 0.9873 | 0.9864 | 0.9931 | 0.9740 |
| E1 | nan | 1.0475 | 1.0473 | 1.0487 | 1.0465 | 1.0516 | 1.0349 |
| F1 | nan | 1.0005 | 1.0000 | 1.0040 | 1.0004 | 1.0020 | 0.9825 |
| F2 | nan | 1.0692 | 1.0683 | 1.0703 | 1.0670 | 1.0696 | 1.0452 |
| G1 | nan | 0.9435 | 0.9421 | 0.9476 | 0.9422 | 0.9398 | 0.9218 |
| I1 | nan | 0.9798 | 0.9797 | 0.9814 | 0.9771 | 0.9816 | 0.9614 |
| I2 | nan | 1.0602 | 1.0610 | 1.0645 | 1.0595 | 1.0607 | 1.0356 |
| N1 | nan | 0.9653 | 0.9610 | 0.9683 | 0.9632 | 0.9600 | 0.9477 |
| NOR | nan | 0.9817 | 0.9848 | 0.9785 | 0.9780 | 0.9845 | 0.9630 |
| P1 | nan | 0.9303 | 0.9277 | 0.9375 | 0.9275 | 0.9283 | 0.9130 |
| POL | 1.0422 | 1.0519 | 1.0509 | 1.0538 | 1.0516 | 1.0528 | 1.0470 |
| ROU | 1.0151 | 1.0370 | 1.0354 | 1.0389 | 1.0358 | 1.0366 | 1.0188 |
| SC0 | nan | 0.9698 | 0.9667 | 0.9694 | 0.9670 | 0.9619 | 0.9492 |
| SP1 | nan | 0.9675 | 0.9687 | 0.9733 | 0.9680 | 0.9687 | 0.9526 |
| SP2 | nan | 1.0448 | 1.0440 | 1.0474 | 1.0441 | 1.0453 | 1.0236 |
| SWZ | 1.0219 | 1.0379 | 1.0380 | 1.0376 | 1.0354 | 1.0342 | 1.0221 |
| T1 | nan | 0.9663 | 0.9660 | 0.9733 | 0.9660 | 0.9680 | 0.9381 |

Log loss by season:

| season | n | bookmaker | elo | elo+platt | dixon_coles | blend | gbm | gbm_odds |
|---|---|---|---|---|---|---|---|---|
| 2023-24 | 7090 | 0.9822 | 1.0015 | 1.0019 | 1.0059 | 1.0013 | 1.0034 | 0.9836 |
| 2024-25 | 6960 | 0.9901 | 1.0121 | 1.0102 | 1.0128 | 1.0098 | 1.0121 | 0.9933 |
| 2025-26 | 6929 | 0.9987 | 1.0182 | 1.0172 | 1.0199 | 1.0166 | 1.0176 | 1.0008 |
| 2026-27 | 3145 | nan | 0.9949 | 0.9952 | 0.9994 | 0.9942 | 0.9945 | 0.9790 |

Gap to the bookmaker (model minus bookmaker log loss; negative = model better), 95% CI from a bootstrap over weeks:

- Elo: +nan  [+0.0179, +0.0226]
- Elo + Platt calibration: +nan  [+0.0172, +0.0218]
- Dixon-Coles: +nan  [+0.0207, +0.0251]
- Elo + Dixon-Coles blend: +nan  [+0.0169, +0.0210]
- Gradient boosting (no odds): +nan  [+0.0182, +0.0229]
- Gradient boosting (with odds): +nan  [+0.0011, +0.0029]

By bookmaker odds source (the benchmark is weaker where Pinnacle closing odds are missing):

| odds source | n | bookmaker | Elo + Dixon-Coles blend | gap |
|---|---|---|---|---|
| avg_closing | 7010 | 0.9892 | 1.0083 | +0.0191 |
| pinnacle_closing | 16963 | 0.9878 | 1.0068 | +0.0190 |

Matches involving a newly promoted team:

| subset | n | bookmaker | Elo | Dixon-Coles | Elo + Dixon-Coles blend |
|---|---|---|---|---|---|
| others | 15992 | nan | 1.0050 | 1.0067 | 1.0039 |
| promoted team | 8132 | nan | 1.0155 | 1.0196 | 1.0137 |

## 3. Calibration on the test period

Expected calibration error (count-weighted |predicted - observed|, 10 bins):

| model | home | draw | away |
|---|---|---|---|
| Bookmaker (closing, margin removed) | nan | nan | nan |
| Dixon-Coles | 0.0067 | 0.0134 | 0.0113 |
| Elo | 0.0096 | 0.0031 | 0.0106 |
| Elo + Dixon-Coles blend | 0.0056 | 0.0050 | 0.0095 |

Reliability table, Elo + Dixon-Coles blend (bins with n >= 30):

| outcome | bin | n | mean predicted | observed |
|---|---|---|---|---|
| home | 0.0-0.1 | 242 | 0.081 | 0.099 |
| home | 0.1-0.2 | 1351 | 0.157 | 0.150 |
| home | 0.2-0.3 | 2906 | 0.257 | 0.265 |
| home | 0.3-0.4 | 5803 | 0.354 | 0.359 |
| home | 0.4-0.5 | 6459 | 0.448 | 0.448 |
| home | 0.5-0.6 | 4027 | 0.544 | 0.542 |
| home | 0.6-0.7 | 1964 | 0.642 | 0.657 |
| home | 0.7-0.8 | 916 | 0.747 | 0.776 |
| home | 0.8-0.9 | 428 | 0.839 | 0.848 |
| draw | 0.0-0.1 | 166 | 0.082 | 0.090 |
| draw | 0.1-0.2 | 2332 | 0.164 | 0.160 |
| draw | 0.2-0.3 | 18631 | 0.261 | 0.267 |
| draw | 0.3-0.4 | 2995 | 0.314 | 0.313 |
| away | 0.0-0.1 | 1063 | 0.070 | 0.051 |
| away | 0.1-0.2 | 3995 | 0.159 | 0.148 |
| away | 0.2-0.3 | 7757 | 0.252 | 0.250 |
| away | 0.3-0.4 | 6028 | 0.345 | 0.334 |
| away | 0.4-0.5 | 2872 | 0.443 | 0.429 |
| away | 0.5-0.6 | 1320 | 0.545 | 0.527 |
| away | 0.6-0.7 | 702 | 0.644 | 0.670 |
| away | 0.7-0.8 | 332 | 0.740 | 0.738 |
| away | 0.8-0.9 | 55 | 0.825 | 0.745 |

## 4. Goals markets (Dixon-Coles)

Calibration choice: fitted on 2020-21..2022-23 (exclusive), scored on 2022-23. Log loss:

| market | none | platt | isotonic | chosen |
|---|---|---|---|---|
| over_1_5 | 0.5685 | 0.5660 | 0.5668 | **platt** |
| over_2_5 | 0.6839 | 0.6812 | 0.6815 | **platt** |
| over_3_5 | 0.5827 | 0.5798 | 0.5801 | **platt** |
| btts | 0.6922 | 0.6887 | 0.6891 | **platt** |

Test period (24124 matches). Log loss (lower is better):

| market | baseline | model raw | model calibrated | bookmaker | calibration error raw -> calibrated |
|---|---|---|---|---|---|
| over_1_5 | 0.5426 | 0.5404 | 0.5380 | - | 0.0238 -> 0.0101 |
| over_2_5 | 0.6893 | 0.6847 | 0.6815 | 0.6712 | 0.0320 -> 0.0187 |
| over_3_5 | 0.6165 | 0.6118 | 0.6089 | - | 0.0248 -> 0.0157 |
| btts | 0.6892 | 0.6887 | 0.6856 | - | 0.0312 -> 0.0142 |

Over/under 2.5 vs bookmaker on 18717 matches: model 0.6820, bookmaker 0.6712, gap +0.0109 [+0.0091, +0.0128]

Calibrated: when the model gave at least X%, how often did it happen?

| market | side | min | n | avg predicted | happened |
|---|---|---|---|---|---|
| over_1_5 | over | 50% | 24124 | 75.5% | 76.5% |
| over_1_5 | over | 60% | 24098 | 75.6% | 76.6% |
| over_1_5 | over | 70% | 20720 | 76.9% | 77.7% |
| over_1_5 | over | 80% | 4695 | 82.7% | 83.6% |
| over_2_5 | over | 50% | 13405 | 56.4% | 58.3% |
| over_2_5 | over | 60% | 2723 | 63.9% | 66.5% |
| over_2_5 | over | 70% | 177 | 73.3% | 76.8% |
| over_2_5 | over | 80% | 8 | 81.0% | 87.5% |
| over_2_5 | under | 50% | 10719 | 55.1% | 53.3% |
| over_2_5 | under | 60% | 1254 | 62.5% | 57.8% |
| over_2_5 | under | 70% | 4 | 70.8% | 50.0% |
| over_3_5 | over | 50% | 139 | 53.8% | 51.1% |
| over_3_5 | over | 60% | 9 | 62.7% | 66.7% |
| over_3_5 | under | 50% | 23985 | 70.7% | 69.2% |
| over_3_5 | under | 60% | 22508 | 71.6% | 70.2% |
| over_3_5 | under | 70% | 13590 | 75.3% | 74.1% |
| over_3_5 | under | 80% | 1558 | 82.1% | 78.0% |
| btts | over | 50% | 18120 | 55.1% | 56.2% |
| btts | over | 60% | 1762 | 62.1% | 62.5% |
| btts | over | 70% | 9 | 72.3% | 44.4% |
| btts | under | 50% | 6004 | 52.7% | 50.4% |
| btts | under | 60% | 45 | 61.2% | 53.3% |

Production calibrators ({'over_1_5': 'platt', 'over_2_5': 'platt', 'over_3_5': 'platt', 'btts': 'platt'}) fitted on 45359 out-of-sample matches -> data/models/goals_calibration.json

## 5. Asian handicap (main line), test period

24124 matches. Home side, stake-weighted: predicted win/push/lose 43.3% / 13.6% / 43.1%, actual 43.4% / 14.1% / 42.6%.
Average profit per unit at our own fair odds: -0.001 (0 = calibrated; negative = we were too optimistic).

| our chance | bets | avg chance | won | push | lost | profit at fair odds |
|---|---|---|---|---|---|---|
| <45% | 106 | 44.6% | 28.3% | 27.8% | 43.9% | -0.088 |
| 45-50% | 24018 | 48.1% | 40.6% | 14.0% | 45.4% | -0.016 |
| 50-55% | 24018 | 51.9% | 45.4% | 14.0% | 40.6% | +0.014 |
| 55-60% | 105 | 55.3% | 43.3% | 28.1% | 28.6% | +0.063 |
| 60%+ | 1 | 62.4% | 100.0% | 0.0% | 0.0% | +0.603 |

Against bookmaker closing AH odds, at the bookmaker's own line (17465 matches, pushes excluded). Log loss, lower is better:

| odds source | n | ours | bookmaker | gap |
|---|---|---|---|---|
| avg_closing | 4959 | 0.7124 | 0.6926 | +0.0198 |
| b365_closing | 1 | 1.0260 | 0.6545 | +0.3715 |
| pinnacle_closing | 12505 | 0.7107 | 0.6922 | +0.0184 |
| ALL | 17465 | 0.7112 | 0.6923 | +0.0188 [+0.0162, +0.0215] |

Backing our side whenever our fair odds beat the closing price (any edge): 14353 bets, avg odds 1.94, profit -525.1 units, ROI -3.7%

Backing our side whenever our fair odds beat the closing price (edge 5%+): 10361 bets, avg odds 1.95, profit -466.9 units, ROI -4.5%

## 6. Half-time result (check of the early-result method), test period

First-half share of goals, fitted before the test period: 0.4448. 18712 matches with half-time scores.
Log loss: model 1.0459 vs league-average baseline 1.0808; accuracy 44.7% vs 40.5%.
Half-time draws: predicted 41.3%, happened 40.5%.

| predicted HT draw | n | avg predicted | happened |
|---|---|---|---|
| 0.2-0.3 | 385 | 27.2% | 26.5% |
| 0.3-0.4 | 6483 | 36.9% | 36.2% |
| 0.4-0.5 | 11353 | 43.9% | 43.1% |
| 0.5-0.6 | 485 | 51.7% | 50.7% |

## 7. Derived markets (one consistent scoreline grid), test period

Baseline = each league's outcome frequencies in earlier seasons. Log loss, lower is better.

| market | n | model | baseline | gap | calibration error |
|---|---|---|---|---|---|
| Result & both teams score | 24124 | 1.6641 | 1.7352 | -0.0712 | 0.3 pts |
| Result & over/under 2.5 | 24124 | 1.6480 | 1.7191 | -0.0711 | 0.4 pts |
| Home team over/under 0.5 | 24124 | 0.5064 | 0.5305 | -0.0241 | 1.6 pts |
| Home team over/under 1.5 | 24124 | 0.6541 | 0.6874 | -0.0334 | 1.0 pts |
| Away team over/under 0.5 | 24124 | 0.5897 | 0.6102 | -0.0205 | 0.9 pts |
| Away team over/under 1.5 | 24124 | 0.6203 | 0.6478 | -0.0275 | 1.1 pts |
| Exact total goals | 24124 | 1.7185 | 1.7294 | -0.0109 | 0.3 pts |
| Odd/even goals | 24124 | 0.6932 | 0.6933 | -0.0001 | 0.7 pts |
| Half-time result | 18712 | 1.0446 | 1.0808 | -0.0362 | 0.3 pts |
| Half-time/full-time | 18712 | 1.8926 | 1.9678 | -0.0751 | 0.4 pts |
| 1st half over/under 0.5 | 18712 | 0.5968 | 0.6001 | -0.0034 | 1.7 pts |
| 1st half over/under 1.5 | 18712 | 0.6424 | 0.6464 | -0.0040 | 1.7 pts |
| Highest-scoring half | 18712 | 1.0714 | 1.0723 | -0.0009 | 0.5 pts |
| Home win to nil | 24124 | 0.5154 | 0.5410 | -0.0256 | 0.4 pts |
| Away win to nil | 24124 | 0.4059 | 0.4313 | -0.0255 | 1.0 pts |
