# Verification (2026-10-19 .. 2026-12-06)

Generated: 2026-12-07T07:29:00+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 306 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.2864 / 2.1779 (n=306) |
| Ashiya | 300 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3053 / 2.1711 (n=288) |
| Omura | 381 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3217 / 2.2307 (n=381) |
| Total | 987 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3058 / 2.1965 (n=975) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 212 | 360 | 20 | 9.4 | 87.1 | 173.4 |
| Ashiya | 224 | 403 | 22 | 9.8 | 77.0 | 178.3 |
| Omura | 282 | 471 | 29 | 10.3 | 103.1 | 180.3 |
| Total | 718 | 1234 | 71 | 9.9 | 89.9 | 177.6 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 8848 | 0.010 | 0.007 |
| (0.02, 0.05] | 4802 | 0.034 | 0.028 |
| (0.05, 0.1] | 3004 | 0.074 | 0.072 |
| (0.1, 0.15] | 1541 | 0.126 | 0.138 |
| (0.15, 0.2] | 825 | 0.170 | 0.189 |
| (0.2, 0.3] | 634 | 0.234 | 0.273 |
| (0.3, 0.5] | 85 | 0.334 | 0.388 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 7 | 7 | 2 | 157.1 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 7 | 7 | 1 | 90.0 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 8 | 8 | 2 | 100.0 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 74 | 74 | 26 | 113.9 | 74.2–158.4 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
