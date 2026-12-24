# Verification (2026-10-19 .. 2026-12-24)

Generated: 2026-12-25T05:50:06+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 426 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3105 / 2.2007 (n=414) |
| Ashiya | 431 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3147 / 2.1728 (n=419) |
| Omura | 477 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3508 / 2.2568 (n=465) |
| Total | 1334 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3263 / 2.2118 (n=1298) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 293 | 501 | 29 | 9.9 | 91.0 | 176.8 |
| Ashiya | 338 | 614 | 32 | 9.5 | 71.6 | 178.6 |
| Omura | 325 | 534 | 31 | 9.5 | 95.9 | 177.9 |
| Total | 956 | 1649 | 92 | 9.6 | 85.4 | 177.8 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 11851 | 0.010 | 0.007 |
| (0.02, 0.05] | 6556 | 0.034 | 0.028 |
| (0.05, 0.1] | 4135 | 0.074 | 0.075 |
| (0.1, 0.15] | 2065 | 0.127 | 0.132 |
| (0.15, 0.2] | 1136 | 0.169 | 0.193 |
| (0.2, 0.3] | 836 | 0.233 | 0.266 |
| (0.3, 0.5] | 100 | 0.335 | 0.410 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 12 | 12 | 3 | 109.2 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 12 | 12 | 3 | 114.2 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 9 | 9 | 2 | 88.9 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 121 | 121 | 45 | 113.0 | 84.4–145.8 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
