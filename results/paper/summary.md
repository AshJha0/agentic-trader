# Forward paper-trading record: 2026-09-29 -> 2026-12-14 (56 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -2.20 | -2.47 | (interval after 60 sessions) |
| core15/B&H vol-target | -3.91 | -3.30 |  |
| core15/Buy&Hold | -8.39 | -2.94 |  |
| etf11/B&H vol-target | -1.51 | -2.01 |  |
| etf11/Buy&Hold | -2.14 | -2.11 |  |
| etf11/TSMOM(12-1) | -2.34 | -3.14 | (interval after 60 sessions) |
| fx15/B&H vol-target | -0.54 | -4.36 |  |
| fx15/Carry | +1.29 | 2.51 | (interval after 60 sessions) |
| fx15/TSMOM(12-1) | +1.17 | 0.59 | (interval after 60 sessions) |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 56.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 9 cell(s) of 2026-12-14, the session the previous run recorded, moved in this run (columns: core15/AgenticTrader, core15/B&H vol-target, core15/Buy&Hold, etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1), fx15/B&H vol-target, fx15/Carry, fx15/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
