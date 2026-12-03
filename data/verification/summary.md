# Verification (2026-10-19 .. 2026-12-03)

Generated: 2026-12-04T02:28:31+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 261 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.2365 / 2.1519 (n=258) |
| Ashiya | 271 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3013 / 2.1734 (n=252) |
| Omura | 333 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.2895 / 2.184 (n=333) |
| Total | 865 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.2768 / 2.171 (n=843) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 189 | 330 | 18 | 9.5 | 87.5 | 174.7 |
| Ashiya | 196 | 353 | 21 | 10.7 | 84.0 | 179.3 |
| Omura | 246 | 414 | 23 | 9.3 | 87.3 | 182.5 |
| Total | 631 | 1097 | 62 | 9.8 | 86.3 | 179.1 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 7834 | 0.010 | 0.007 |
| (0.02, 0.05] | 4148 | 0.034 | 0.026 |
| (0.05, 0.1] | 2611 | 0.074 | 0.072 |
| (0.1, 0.15] | 1337 | 0.127 | 0.137 |
| (0.15, 0.2] | 722 | 0.170 | 0.198 |
| (0.2, 0.3] | 564 | 0.235 | 0.277 |
| (0.3, 0.5] | 83 | 0.335 | 0.386 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 5 | 5 | 2 | 220.0 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 5 | 5 | 1 | 126.0 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 7 | 7 | 2 | 114.3 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 56 | 56 | 19 | 107.0 | 61.1–159.5 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
