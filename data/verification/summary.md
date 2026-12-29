# Verification (2026-10-19 .. 2026-12-28)

Generated: 2026-12-29T09:18:09+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 474 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3397 / 2.2153 (n=462) |
| Ashiya | 431 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3147 / 2.1728 (n=419) |
| Omura | 517 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3229 / 2.2199 (n=505) |
| Total | 1422 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.326 / 2.2041 (n=1386) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 335 | 582 | 30 | 9.0 | 84.4 | 180.2 |
| Ashiya | 338 | 614 | 32 | 9.5 | 71.6 | 178.6 |
| Omura | 358 | 596 | 33 | 9.2 | 89.3 | 178.4 |
| Total | 1031 | 1792 | 95 | 9.2 | 81.7 | 179.1 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 12652 | 0.011 | 0.007 |
| (0.02, 0.05] | 6977 | 0.034 | 0.028 |
| (0.05, 0.1] | 4402 | 0.074 | 0.075 |
| (0.1, 0.15] | 2197 | 0.127 | 0.131 |
| (0.15, 0.2] | 1206 | 0.169 | 0.187 |
| (0.2, 0.3] | 900 | 0.233 | 0.271 |
| (0.3, 0.5] | 105 | 0.336 | 0.419 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 12 | 12 | 3 | 109.2 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 12 | 12 | 3 | 114.2 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 11 | 11 | 2 | 72.7 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 140 | 140 | 52 | 111.1 | 83.6–138.4 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
