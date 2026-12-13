# Verification (2026-10-19 .. 2026-12-12)

Generated: 2026-12-13T15:05:17+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 342 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.2848 / 2.1794 (n=342) |
| Ashiya | 336 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3136 / 2.1738 (n=324) |
| Omura | 393 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3175 / 2.2297 (n=393) |
| Total | 1071 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3058 / 2.1964 (n=1059) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 233 | 394 | 23 | 9.9 | 92.8 | 173.7 |
| Ashiya | 252 | 461 | 25 | 9.9 | 78.6 | 178.1 |
| Omura | 291 | 483 | 30 | 10.3 | 104.0 | 179.8 |
| Total | 776 | 1338 | 78 | 10.1 | 92.0 | 177.4 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 9584 | 0.010 | 0.007 |
| (0.02, 0.05] | 5206 | 0.034 | 0.027 |
| (0.05, 0.1] | 3276 | 0.074 | 0.074 |
| (0.1, 0.15] | 1689 | 0.127 | 0.139 |
| (0.15, 0.2] | 902 | 0.170 | 0.185 |
| (0.2, 0.3] | 674 | 0.234 | 0.273 |
| (0.3, 0.5] | 88 | 0.335 | 0.398 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 8 | 8 | 2 | 137.5 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 8 | 8 | 1 | 78.8 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 8 | 8 | 2 | 100.0 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 82 | 82 | 31 | 122.2 | 85.6–167.3 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
