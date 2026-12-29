# Verification (2026-10-19 .. 2026-12-29)

Generated: 2026-12-30T06:55:54+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 474 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3391 / 2.2155 (n=474) |
| Ashiya | 443 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3147 / 2.1728 (n=419) |
| Omura | 529 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3224 / 2.2204 (n=517) |
| Total | 1446 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3257 / 2.2046 (n=1410) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 345 | 598 | 30 | 8.7 | 82.1 | 180.1 |
| Ashiya | 338 | 614 | 32 | 9.5 | 71.6 | 178.6 |
| Omura | 368 | 611 | 35 | 9.5 | 98.2 | 178.5 |
| Total | 1051 | 1823 | 97 | 9.2 | 84.0 | 179.1 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 12866 | 0.011 | 0.007 |
| (0.02, 0.05] | 7097 | 0.034 | 0.028 |
| (0.05, 0.1] | 4474 | 0.074 | 0.075 |
| (0.1, 0.15] | 2232 | 0.127 | 0.130 |
| (0.15, 0.2] | 1225 | 0.169 | 0.189 |
| (0.2, 0.3] | 919 | 0.233 | 0.269 |
| (0.3, 0.5] | 106 | 0.337 | 0.424 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 12 | 12 | 3 | 109.2 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 12 | 12 | 3 | 114.2 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 11 | 11 | 2 | 72.7 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 142 | 142 | 54 | 113.2 | 86.9–144.2 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
