# Forward paper-trading record: 2026-09-29 -> 2026-12-17 (59 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -1.82 | -2.04 | (interval after 60 sessions) |
| core15/B&H vol-target | -3.61 | -2.89 |  |
| core15/Buy&Hold | -6.79 | -2.17 |  |
| etf11/B&H vol-target | -1.42 | -1.90 |  |
| etf11/Buy&Hold | -1.86 | -1.86 |  |
| etf11/TSMOM(12-1) | -1.78 | -2.45 | (interval after 60 sessions) |
| fx15/B&H vol-target | -0.66 | -4.65 |  |
| fx15/Carry | +1.25 | 1.88 | (interval after 60 sessions) |
| fx15/TSMOM(12-1) | +1.27 | 0.64 | (interval after 60 sessions) |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 59.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 10 cell(s) of 2026-12-16, the session the previous run recorded, moved in this run (columns: core15/AgenticTrader, core15/B&H vol-target, core15/Buy&Hold, etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1), fx15/B&H vol-target, fx15/Carry, fx15/TSMOM(12-1), rf). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
