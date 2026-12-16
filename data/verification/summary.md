# Verification (2026-10-19 .. 2026-12-15)

Generated: 2026-12-16T16:27:47+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 378 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.2928 / 2.1906 (n=378) |
| Ashiya | 360 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3073 / 2.1763 (n=348) |
| Omura | 405 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3212 / 2.2352 (n=405) |
| Total | 1143 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3074 / 2.2022 (n=1131) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 265 | 456 | 28 | 10.6 | 92.1 | 176.6 |
| Ashiya | 276 | 497 | 29 | 10.5 | 80.8 | 177.3 |
| Omura | 295 | 489 | 30 | 10.2 | 102.7 | 179.2 |
| Total | 836 | 1442 | 87 | 10.4 | 91.8 | 177.7 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 10248 | 0.010 | 0.007 |
| (0.02, 0.05] | 5532 | 0.034 | 0.028 |
| (0.05, 0.1] | 3506 | 0.074 | 0.074 |
| (0.1, 0.15] | 1790 | 0.127 | 0.135 |
| (0.15, 0.2] | 966 | 0.169 | 0.186 |
| (0.2, 0.3] | 723 | 0.234 | 0.275 |
| (0.3, 0.5] | 94 | 0.335 | 0.394 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 10 | 10 | 2 | 110.0 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 10 | 10 | 2 | 116.0 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 8 | 8 | 2 | 100.0 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 96 | 96 | 36 | 118.9 | 84.0–160.0 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
