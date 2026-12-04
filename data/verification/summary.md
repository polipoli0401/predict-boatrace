# Verification (2026-10-19 .. 2026-12-04)

Generated: 2026-12-05T07:43:27+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 282 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.2536 / 2.1712 (n=282) |
| Ashiya | 288 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.2984 / 2.1599 (n=276) |
| Omura | 357 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3072 / 2.2095 (n=357) |
| Total | 927 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.288 / 2.1827 (n=915) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 201 | 343 | 19 | 9.5 | 87.9 | 174.4 |
| Ashiya | 212 | 383 | 21 | 9.9 | 77.4 | 179.1 |
| Omura | 264 | 443 | 25 | 9.5 | 88.5 | 181.5 |
| Total | 677 | 1169 | 65 | 9.6 | 84.7 | 178.6 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 8357 | 0.010 | 0.007 |
| (0.02, 0.05] | 4470 | 0.034 | 0.026 |
| (0.05, 0.1] | 2810 | 0.074 | 0.071 |
| (0.1, 0.15] | 1447 | 0.127 | 0.138 |
| (0.15, 0.2] | 771 | 0.170 | 0.198 |
| (0.2, 0.3] | 601 | 0.234 | 0.273 |
| (0.3, 0.5] | 83 | 0.335 | 0.386 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 6 | 6 | 2 | 183.3 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 6 | 6 | 1 | 105.0 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 7 | 7 | 2 | 114.3 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 65 | 65 | 23 | 109.4 | 68.5–157.1 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
