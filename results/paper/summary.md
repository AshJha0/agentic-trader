# Forward paper-trading record: 2026-09-29 -> 2026-11-30 (46 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -0.95 | -1.54 | (interval after 60 sessions) |
| core15/B&H vol-target | -1.83 | -2.03 |  |
| core15/Buy&Hold | -3.83 | -1.63 |  |
| etf11/B&H vol-target | -0.75 | -1.45 |  |
| etf11/Buy&Hold | -1.15 | -1.54 |  |
| etf11/TSMOM(12-1) | -1.45 | -2.51 | (interval after 60 sessions) |
| fx15/B&H vol-target | -0.74 | -5.43 |  |
| fx15/Carry | +0.96 | 1.82 | (interval after 60 sessions) |
| fx15/TSMOM(12-1) | +0.74 | 0.08 | (interval after 60 sessions) |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 46.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 3 cell(s) of 2026-11-25, the session the previous run recorded, moved in this run (columns: etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
