# Verification (2026-10-19 .. 2026-12-31)

Generated: 2027-01-01T06:31:40+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 486 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3391 / 2.2155 (n=474) |
| Ashiya | 466 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3227 / 2.1832 (n=443) |
| Omura | 541 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3201 / 2.217 (n=529) |
| Total | 1493 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3271 / 2.2061 (n=1446) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 345 | 598 | 30 | 8.7 | 82.1 | 180.1 |
| Ashiya | 360 | 647 | 35 | 9.7 | 74.7 | 178.6 |
| Omura | 379 | 629 | 36 | 9.5 | 97.6 | 178.9 |
| Total | 1084 | 1874 | 101 | 9.3 | 84.8 | 179.2 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 13264 | 0.011 | 0.007 |
| (0.02, 0.05] | 7345 | 0.034 | 0.028 |
| (0.05, 0.1] | 4621 | 0.074 | 0.075 |
| (0.1, 0.15] | 2307 | 0.127 | 0.130 |
| (0.15, 0.2] | 1266 | 0.169 | 0.190 |
| (0.2, 0.3] | 947 | 0.233 | 0.267 |
| (0.3, 0.5] | 109 | 0.338 | 0.413 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 14 | 14 | 3 | 93.6 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 14 | 14 | 3 | 97.9 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 11 | 11 | 2 | 72.7 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 146 | 146 | 54 | 110.1 | 83.6–138.6 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
