# Forward paper-trading record: 2026-09-29 -> 2026-12-09 (53 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -1.01 | -1.57 | (interval after 60 sessions) |
| core15/B&H vol-target | -2.31 | -2.30 |  |
| core15/Buy&Hold | -5.54 | -2.12 |  |
| etf11/B&H vol-target | -0.71 | -1.35 |  |
| etf11/Buy&Hold | -0.98 | -1.35 |  |
| etf11/TSMOM(12-1) | -1.29 | -2.22 | (interval after 60 sessions) |
| fx15/B&H vol-target | -0.55 | -4.56 |  |
| fx15/Carry | +1.17 | 2.13 | (interval after 60 sessions) |
| fx15/TSMOM(12-1) | +0.83 | 0.03 | (interval after 60 sessions) |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 53.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 4 cell(s) of 2026-12-08, the session the previous run recorded, moved in this run (columns: core15/AgenticTrader, etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
