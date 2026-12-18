# Verification (2026-10-19 .. 2026-12-18)

Generated: 2026-12-19T05:00:55+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 402 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3049 / 2.1953 (n=402) |
| Ashiya | 371 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3073 / 2.1763 (n=348) |
| Omura | 441 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3261 / 2.2394 (n=429) |
| Total | 1214 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3133 / 2.2057 (n=1179) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 282 | 480 | 29 | 10.3 | 95.0 | 176.9 |
| Ashiya | 276 | 497 | 29 | 10.5 | 80.8 | 177.3 |
| Omura | 308 | 508 | 31 | 10.1 | 100.8 | 178.7 |
| Total | 866 | 1485 | 89 | 10.3 | 92.2 | 177.6 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 10880 | 0.010 | 0.007 |
| (0.02, 0.05] | 5893 | 0.034 | 0.029 |
| (0.05, 0.1] | 3718 | 0.074 | 0.076 |
| (0.1, 0.15] | 1884 | 0.127 | 0.132 |
| (0.15, 0.2] | 1036 | 0.170 | 0.187 |
| (0.2, 0.3] | 773 | 0.233 | 0.265 |
| (0.3, 0.5] | 95 | 0.335 | 0.400 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 11 | 11 | 2 | 100.0 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 11 | 11 | 2 | 105.5 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 8 | 8 | 2 | 100.0 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 101 | 101 | 37 | 115.3 | 81.6–154.5 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
