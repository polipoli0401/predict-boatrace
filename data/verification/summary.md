# Verification (2026-10-19 .. 2026-12-26)

Generated: 2026-12-27T04:40:09+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 450 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3193 / 2.2022 (n=438) |
| Ashiya | 431 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3147 / 2.1728 (n=419) |
| Omura | 493 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3388 / 2.242 (n=481) |
| Total | 1374 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3248 / 2.2073 (n=1338) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 315 | 543 | 30 | 9.5 | 90.5 | 180.0 |
| Ashiya | 338 | 614 | 32 | 9.5 | 71.6 | 178.6 |
| Omura | 338 | 558 | 32 | 9.5 | 93.3 | 177.6 |
| Total | 991 | 1715 | 94 | 9.5 | 84.7 | 178.7 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 12208 | 0.010 | 0.007 |
| (0.02, 0.05] | 6753 | 0.034 | 0.028 |
| (0.05, 0.1] | 4258 | 0.074 | 0.074 |
| (0.1, 0.15] | 2125 | 0.127 | 0.130 |
| (0.15, 0.2] | 1166 | 0.169 | 0.191 |
| (0.2, 0.3] | 866 | 0.233 | 0.270 |
| (0.3, 0.5] | 103 | 0.335 | 0.417 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 12 | 12 | 3 | 109.2 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 12 | 12 | 3 | 114.2 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 10 | 10 | 2 | 80.0 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 130 | 130 | 50 | 115.9 | 86.3–145.2 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
