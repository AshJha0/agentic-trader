# Forward paper-trading record: 2026-09-29 -> 2026-12-31 (68 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -0.91 | -1.31 | +0.87 [-0.06, +2.14] p 0.115 |
| core15/B&H vol-target | -2.79 | -2.17 |  |
| core15/Buy&Hold | -5.37 | -1.59 |  |
| etf11/B&H vol-target | -2.71 | -2.75 |  |
| etf11/Buy&Hold | -3.26 | -2.64 |  |
| etf11/TSMOM(12-1) | -2.00 | -2.55 | +0.20 [-1.89, +2.57] p 0.859 |
| fx15/B&H vol-target | -0.74 | -4.75 |  |
| fx15/Carry | +1.56 | 2.53 | +7.27 [+2.36, +12.87] p 0.007 |
| fx15/TSMOM(12-1) | +1.85 | 1.27 | +6.02 [+1.71, +10.24] p 0.004 |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 68.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 3 cell(s) of 2026-12-30, the session the previous run recorded, moved in this run (columns: etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
