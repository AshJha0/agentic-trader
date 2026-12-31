# Forward paper-trading record: 2026-09-29 -> 2026-12-29 (66 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -0.70 | -1.16 | +0.66 [-0.19, +1.75] p 0.185 |
| core15/B&H vol-target | -2.15 | -1.82 |  |
| core15/Buy&Hold | -4.25 | -1.31 |  |
| etf11/B&H vol-target | -1.81 | -2.14 |  |
| etf11/Buy&Hold | -2.34 | -2.11 |  |
| etf11/TSMOM(12-1) | -1.87 | -2.46 | -0.32 [-2.19, +1.59] p 0.734 |
| fx15/B&H vol-target | -0.63 | -4.45 |  |
| fx15/Carry | +1.49 | 2.39 | +6.84 [+2.04, +12.15] p 0.008 |
| fx15/TSMOM(12-1) | +1.49 | 0.79 | +5.23 [+1.23, +8.91] p 0.007 |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 66.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 3 cell(s) of 2026-12-28, the session the previous run recorded, moved in this run (columns: etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
