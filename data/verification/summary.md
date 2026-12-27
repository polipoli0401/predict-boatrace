# Verification (2026-10-19 .. 2026-12-27)

Generated: 2026-12-28T04:59:16+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 462 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3233 / 2.2058 (n=450) |
| Ashiya | 431 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3147 / 2.1728 (n=419) |
| Omura | 505 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3318 / 2.2315 (n=493) |
| Total | 1398 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3238 / 2.2049 (n=1362) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 323 | 559 | 30 | 9.3 | 87.9 | 180.1 |
| Ashiya | 338 | 614 | 32 | 9.5 | 71.6 | 178.6 |
| Omura | 349 | 580 | 33 | 9.5 | 91.8 | 178.0 |
| Total | 1010 | 1753 | 95 | 9.4 | 83.5 | 178.9 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 12438 | 0.010 | 0.008 |
| (0.02, 0.05] | 6854 | 0.034 | 0.029 |
| (0.05, 0.1] | 4334 | 0.074 | 0.074 |
| (0.1, 0.15] | 2159 | 0.127 | 0.129 |
| (0.15, 0.2] | 1187 | 0.169 | 0.190 |
| (0.2, 0.3] | 883 | 0.233 | 0.272 |
| (0.3, 0.5] | 104 | 0.336 | 0.423 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 12 | 12 | 3 | 109.2 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 12 | 12 | 3 | 114.2 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 11 | 11 | 2 | 72.7 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 139 | 139 | 52 | 111.9 | 85.0–141.2 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
