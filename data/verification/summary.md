# Verification (2026-10-19 .. 2026-12-11)

Generated: 2026-12-12T16:50:30+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 330 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.2816 / 2.1717 (n=330) |
| Ashiya | 324 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3091 / 2.1682 (n=312) |
| Omura | 393 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3175 / 2.2297 (n=393) |
| Total | 1047 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3035 / 2.1926 (n=1035) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 225 | 381 | 21 | 9.3 | 88.8 | 173.6 |
| Ashiya | 242 | 441 | 24 | 9.9 | 76.6 | 177.8 |
| Omura | 291 | 483 | 30 | 10.3 | 104.0 | 179.8 |
| Total | 758 | 1305 | 75 | 9.9 | 90.3 | 177.3 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 9368 | 0.010 | 0.007 |
| (0.02, 0.05] | 5096 | 0.034 | 0.027 |
| (0.05, 0.1] | 3198 | 0.074 | 0.073 |
| (0.1, 0.15] | 1650 | 0.127 | 0.140 |
| (0.15, 0.2] | 875 | 0.170 | 0.187 |
| (0.2, 0.3] | 666 | 0.234 | 0.273 |
| (0.3, 0.5] | 86 | 0.335 | 0.384 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 8 | 8 | 2 | 137.5 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 8 | 8 | 1 | 78.8 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 8 | 8 | 2 | 100.0 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 80 | 80 | 30 | 121.6 | 81.7–164.6 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
