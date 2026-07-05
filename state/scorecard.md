# SCORECARD
Maintained by the weekly resolver routine only. Human reads; daily routine does not load.
Brier = (p - outcome)^2 per prediction, outcome in {0,1}. Lower is better.
Benchmarks: 0.25 = zero skill (always saying 50%). A well-calibrated macro forecaster on
binary market/data questions typically lands ~0.15-0.20. Flag any domain > 0.25.

Last updated: (never — no resolved predictions yet)

## Rolling 90-day Brier
| Scope | N resolved | Brier | Flag |
|---|---|---|---|
| Overall | 0 | — | — |

## By domain
| Domain | N | Brier | Flag |
|---|---|---|---|
| (populates on first resolution) | | | |

## By horizon bucket
| Bucket | N | Brier |
|---|---|---|
| <2 weeks | 0 | — |
| 2-8 weeks | 0 | — |
| >8 weeks | 0 | — |

## Calibration bins (predicted probability vs realized frequency)
| Bin | N | Realized | Gap | Flag if gap >15pts |
|---|---|---|---|---|
| 50-60% | 0 | — | — | |
| 60-70% | 0 | — | — | |
| 70-80% | 0 | — | — | |
| 80-90% | 0 | — | — | |
| 90-100% | 0 | — | — | |

## Alerts & notes
(resolver appends CALIBRATION ALERT lines here; retrospective consumes them)
