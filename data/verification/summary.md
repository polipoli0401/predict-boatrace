# Verification (2026-10-19 .. 2026-12-23)

Generated: 2026-12-24T05:53:42+09:00

## By stadium (candidates = last pre-deadline decision, 100 JPY per ticket)

| Stadium | Predicted races | Candidate races | Tickets | Hits | Hit % | Invested | Returned | ROI % | Mean exp. return % | Log-loss (model / market) |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokuyama | 414 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3049 / 2.1953 (n=402) |
| Ashiya | 431 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3141 / 2.1643 (n=407) |
| Omura | 465 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3508 / 2.2568 (n=465) |
| Total | 1310 | 0 | 0 | 0 | — | 0 | 0 | — | — | 2.3246 / 2.2078 (n=1274) |

## Rule applied with closing odds (reference)

The decision rule applied after the fact with closing odds. Closing odds are not known at decision time, so this is not the result of actual candidates.

| Stadium | Races | Tickets | Hits | Hit % | ROI % | Mean exp. return % |
|---|---|---|---|---|---|---|
| Tokuyama | 282 | 480 | 29 | 10.3 | 95.0 | 176.9 |
| Ashiya | 328 | 592 | 30 | 9.1 | 70.5 | 178.3 |
| Omura | 325 | 534 | 31 | 9.5 | 95.9 | 177.9 |
| Total | 935 | 1606 | 90 | 9.6 | 86.3 | 177.7 |

## Probability calibration (all combinations)

| Probability band | N | Mean predicted | Observed |
|---|---|---|---|
| (0.0, 0.02] | 11627 | 0.010 | 0.007 |
| (0.02, 0.05] | 6447 | 0.034 | 0.028 |
| (0.05, 0.1] | 4061 | 0.074 | 0.075 |
| (0.1, 0.15] | 2031 | 0.127 | 0.133 |
| (0.15, 0.2] | 1114 | 0.169 | 0.190 |
| (0.2, 0.3] | 823 | 0.233 | 0.266 |
| (0.3, 0.5] | 96 | 0.335 | 0.396 |
| (0.5, 1.0] | 1 | 0.636 | 0.000 |

Lower log-loss is better. Market = closing odds inverted and normalised. Small samples fluctuate strongly; do not act on them.

## Tracked strategies (new races only, pre-registered)

| Strategy | Since | Races | Tickets | Hits | ROI % | ROI 95% CI | Past (selection / test) |
|---|---|---|---|---|---|---|---|
| Favourite trio, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 11 | 11 | 2 | 100.0 | — | 145.2% (n=61) / 143.0% (n=64) |
| Top-3 by P(top-3) box, 1 ticket (top win prob 30-40%, gap >= 20%) | 2026-11-20 | 11 | 11 | 2 | 105.5 | — | 131.5% (n=61) / 115.5% (n=64) |
| Omura only: top-3 by P(top-3) box, 1 ticket (top win prob 20-30%) | 2026-11-20 | 8 | 8 | 2 | 100.0 | — | 100.6% (n=65) / 103.5% (n=60) |
| Win bet on the model's top boat when it is not the market favourite | 2026-11-20 | 114 | 114 | 42 | 112.9 | 81.7–146.0 | 115.7% (n=524) / 125.2% (n=409) |

A strategy counts as confirmed only if its ROI stays above 100% on new races with the lower CI bound above 100% (needs several hundred races).
