# Forward paper-trading record: 2026-09-29 -> 2026-12-23 (63 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -0.93 | -1.33 | +0.65 [-0.22, +1.68] p 0.188 |
| core15/B&H vol-target | -2.37 | -1.98 |  |
| core15/Buy&Hold | -4.46 | -1.39 |  |
| etf11/B&H vol-target | -1.46 | -1.89 |  |
| etf11/Buy&Hold | -1.92 | -1.86 |  |
| etf11/TSMOM(12-1) | -1.71 | -2.35 | -0.46 [-2.27, +1.36] p 0.620 |
| fx15/B&H vol-target | -0.69 | -4.62 |  |
| fx15/Carry | +1.36 | 2.05 | +6.66 [+1.81, +11.91] p 0.009 |
| fx15/TSMOM(12-1) | +1.32 | 0.60 | +5.22 [+1.07, +9.23] p 0.012 |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 63.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 4 cell(s) of 2026-12-22, the session the previous run recorded, moved in this run (columns: core15/AgenticTrader, etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
