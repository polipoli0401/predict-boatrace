# Verification (2026-10-19 .. 2026-12-08)

Generated: 2026-12-10T14:56:53+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 330 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.2816 / 2.1717 (n=330) |
| Ashiya | 300 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3053 / 2.1711 (n=288) |
| Omura | 393 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3175 / 2.2297 (n=393) |
| Total | 1023 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3023 / 2.194 (n=1011) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 225 | 381 | 21 | 9.3 | 88.8 | 173.6 |
| Ashiya | 224 | 403 | 22 | 9.8 | 77.0 | 178.3 |
| Omura | 291 | 483 | 30 | 10.3 | 104.0 | 179.8 |
| Total | 740 | 1267 | 73 | 9.9 | 90.8 | 177.5 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 9160 | 0.010 | 0.007 |
| (0.02, 0.05] | 4991 | 0.034 | 0.027 |
| (0.05, 0.1] | 3107 | 0.074 | 0.072 |
| (0.1, 0.15] | 1599 | 0.127 | 0.140 |
| (0.15, 0.2] | 860 | 0.170 | 0.187 |
| (0.2, 0.3] | 657 | 0.234 | 0.273 |
| (0.3, 0.5] | 85 | 0.334 | 0.388 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 8 | 8 | 2 | 137.5 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 8 | 8 | 1 | 78.8 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 8 | 8 | 2 | 100.0 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 77 | 77 | 28 | 116.2 | 78.7–161.3 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
