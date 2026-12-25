# Verification (2026-10-19 .. 2026-12-25)

Generated: 2026-12-26T05:49:44+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 438 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3137 / 2.202 (n=426) |
| Ashiya | 431 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3147 / 2.1728 (n=419) |
| Omura | 481 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3354 / 2.242 (n=477) |
| Total | 1350 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3219 / 2.2072 (n=1322) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 305 | 524 | 30 | 9.8 | 93.7 | 178.0 |
| Ashiya | 338 | 614 | 32 | 9.5 | 71.6 | 178.6 |
| Omura | 334 | 549 | 32 | 9.6 | 94.9 | 177.9 |
| Total | 977 | 1687 | 94 | 9.6 | 86.1 | 178.2 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 11983 | 0.010 | 0.007 |
| (0.02, 0.05] | 6641 | 0.034 | 0.028 |
| (0.05, 0.1] | 4188 | 0.074 | 0.075 |
| (0.1, 0.15] | 2093 | 0.127 | 0.131 |
| (0.15, 0.2] | 1148 | 0.169 | 0.192 |
| (0.2, 0.3] | 845 | 0.233 | 0.268 |
| (0.3, 0.5] | 101 | 0.335 | 0.406 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 12 | 12 | 3 | 109.2 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 12 | 12 | 3 | 114.2 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 9 | 9 | 2 | 88.9 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 124 | 124 | 48 | 117.5 | 88.6–149.0 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
