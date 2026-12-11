# Forward paper-trading record: 2026-09-29 -> 2026-12-10 (54 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -1.78 | -2.15 | (interval after 60 sessions) |
| core15/B&H vol-target | -3.19 | -2.84 |  |
| core15/Buy&Hold | -7.33 | -2.64 |  |
| etf11/B&H vol-target | -1.35 | -1.88 |  |
| etf11/Buy&Hold | -1.87 | -1.94 |  |
| etf11/TSMOM(12-1) | -1.98 | -2.81 | (interval after 60 sessions) |
| fx15/B&H vol-target | -0.42 | -4.05 |  |
| fx15/Carry | +1.23 | 2.37 | (interval after 60 sessions) |
| fx15/TSMOM(12-1) | +0.91 | 0.15 | (interval after 60 sessions) |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 54.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 3 cell(s) of 2026-12-09, the session the previous run recorded, moved in this run (columns: etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
