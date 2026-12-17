# Forward paper-trading record: 2026-09-29 -> 2026-12-15 (57 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -2.55 | -2.72 | (interval after 60 sessions) |
| core15/B&H vol-target | -4.46 | -3.62 |  |
| core15/Buy&Hold | -9.46 | -3.25 |  |
| etf11/B&H vol-target | -1.63 | -2.10 |  |
| etf11/Buy&Hold | -2.33 | -2.24 |  |
| etf11/TSMOM(12-1) | -2.50 | -3.29 | (interval after 60 sessions) |
| fx15/B&H vol-target | -0.57 | -4.46 |  |
| fx15/Carry | +1.28 | 2.30 | (interval after 60 sessions) |
| fx15/TSMOM(12-1) | +1.14 | 0.51 | (interval after 60 sessions) |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 57.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 9 cell(s) of 2026-12-14, the session the previous run recorded, moved in this run (columns: core15/AgenticTrader, core15/B&H vol-target, core15/Buy&Hold, etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1), fx15/B&H vol-target, fx15/Carry, fx15/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
