# Verification (2026-10-19 .. 2026-12-17)

Generated: 2026-12-18T04:56:21+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 402 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3011 / 2.1927 (n=390) |
| Ashiya | 360 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3073 / 2.1763 (n=348) |
| Omura | 429 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3231 / 2.2377 (n=417) |
| Total | 1191 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3109 / 2.204 (n=1155) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 271 | 465 | 29 | 10.7 | 98.0 | 176.5 |
| Ashiya | 276 | 497 | 29 | 10.5 | 80.8 | 177.3 |
| Omura | 301 | 498 | 31 | 10.3 | 102.9 | 179.1 |
| Total | 848 | 1460 | 89 | 10.5 | 93.8 | 177.6 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 10695 | 0.010 | 0.007 |
| (0.02, 0.05] | 5760 | 0.034 | 0.028 |
| (0.05, 0.1] | 3639 | 0.074 | 0.075 |
| (0.1, 0.15] | 1854 | 0.127 | 0.133 |
| (0.15, 0.2] | 1017 | 0.169 | 0.189 |
| (0.2, 0.3] | 759 | 0.234 | 0.270 |
| (0.3, 0.5] | 95 | 0.335 | 0.400 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 10 | 10 | 2 | 110.0 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 10 | 10 | 2 | 116.0 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 8 | 8 | 2 | 100.0 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 99 | 99 | 36 | 115.3 | 81.3–151.9 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
