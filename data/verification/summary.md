# Verification (2026-10-19 .. 2026-12-05)

Generated: 2026-12-06T07:28:19+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 294 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.2674 / 2.167 (n=294) |
| Ashiya | 300 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3053 / 2.1711 (n=288) |
| Omura | 369 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.314 / 2.221 (n=369) |
| Total | 963 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.297 / 2.1892 (n=951) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 205 | 349 | 20 | 9.8 | 89.8 | 174.2 |
| Ashiya | 224 | 403 | 22 | 9.8 | 77.0 | 178.3 |
| Omura | 273 | 458 | 28 | 10.3 | 103.1 | 181.3 |
| Total | 702 | 1210 | 70 | 10.0 | 90.6 | 178.2 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 8636 | 0.010 | 0.007 |
| (0.02, 0.05] | 4676 | 0.034 | 0.027 |
| (0.05, 0.1] | 2936 | 0.074 | 0.071 |
| (0.1, 0.15] | 1513 | 0.126 | 0.138 |
| (0.15, 0.2] | 796 | 0.170 | 0.194 |
| (0.2, 0.3] | 618 | 0.234 | 0.274 |
| (0.3, 0.5] | 84 | 0.335 | 0.393 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 7 | 7 | 2 | 157.1 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 7 | 7 | 1 | 90.0 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 8 | 8 | 2 | 100.0 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 71 | 71 | 25 | 115.4 | 73.0–164.1 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
