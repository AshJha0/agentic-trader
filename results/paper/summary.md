# Forward paper-trading record: 2026-09-29 -> 2026-12-11 (55 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -1.83 | -2.18 | (interval after 60 sessions) |
| core15/B&H vol-target | -3.49 | -3.04 |  |
| core15/Buy&Hold | -7.41 | -2.65 |  |
| etf11/B&H vol-target | -1.45 | -1.96 |  |
| etf11/Buy&Hold | -1.96 | -2.00 |  |
| etf11/TSMOM(12-1) | -2.15 | -2.97 | (interval after 60 sessions) |
| fx15/B&H vol-target | -0.57 | -4.46 |  |
| fx15/Carry | +1.29 | 2.58 | (interval after 60 sessions) |
| fx15/TSMOM(12-1) | +1.24 | 0.77 | (interval after 60 sessions) |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 55.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 3 cell(s) of 2026-12-10, the session the previous run recorded, moved in this run (columns: etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
