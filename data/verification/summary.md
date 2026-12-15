# Verification (2026-10-19 .. 2026-12-14)

Generated: 2026-12-15T21:11:52+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 366 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.2921 / 2.1953 (n=366) |
| Ashiya | 360 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3073 / 2.1763 (n=348) |
| Omura | 393 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3175 / 2.2297 (n=393) |
| Total | 1119 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3059 / 2.2015 (n=1107) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 255 | 436 | 26 | 10.2 | 94.2 | 175.2 |
| Ashiya | 276 | 497 | 29 | 10.5 | 80.8 | 177.3 |
| Omura | 291 | 483 | 30 | 10.3 | 104.0 | 179.8 |
| Total | 822 | 1416 | 85 | 10.3 | 92.8 | 177.5 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 10022 | 0.010 | 0.007 |
| (0.02, 0.05] | 5427 | 0.034 | 0.028 |
| (0.05, 0.1] | 3432 | 0.074 | 0.075 |
| (0.1, 0.15] | 1755 | 0.127 | 0.137 |
| (0.15, 0.2] | 944 | 0.169 | 0.183 |
| (0.2, 0.3] | 707 | 0.234 | 0.276 |
| (0.3, 0.5] | 92 | 0.335 | 0.391 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 9 | 9 | 2 | 122.2 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 9 | 9 | 2 | 128.9 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 8 | 8 | 2 | 100.0 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 95 | 95 | 36 | 120.1 | 84.4–158.9 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
