# Verification (2026-10-19 .. 2027-01-01)

Generated: 2027-01-02T06:49:10+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 498 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3511 / 2.2238 (n=486) |
| Ashiya | 478 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3236 / 2.1867 (n=454) |
| Omura | 553 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3139 / 2.2079 (n=541) |
| Total | 1529 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3291 / 2.2066 (n=1481) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 355 | 617 | 31 | 8.7 | 82.0 | 180.2 |
| Ashiya | 370 | 662 | 37 | 10.0 | 77.3 | 178.5 |
| Omura | 388 | 645 | 37 | 9.5 | 96.7 | 179.5 |
| Total | 1113 | 1924 | 105 | 9.4 | 85.3 | 179.3 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 13559 | 0.011 | 0.007 |
| (0.02, 0.05] | 7532 | 0.034 | 0.028 |
| (0.05, 0.1] | 4751 | 0.074 | 0.076 |
| (0.1, 0.15] | 2374 | 0.127 | 0.132 |
| (0.15, 0.2] | 1281 | 0.169 | 0.189 |
| (0.2, 0.3] | 971 | 0.233 | 0.263 |
| (0.3, 0.5] | 111 | 0.338 | 0.405 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 14 | 14 | 3 | 93.6 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 14 | 14 | 3 | 97.9 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 13 | 13 | 2 | 61.5 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 152 | 152 | 56 | 111.4 | 85.7–140.1 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
