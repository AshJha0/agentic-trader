# Forward paper-trading record: 2026-09-29 -> 2026-12-18 (60 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -1.41 | -1.69 | +0.72 [-0.18, +1.78] p 0.148 |
| core15/B&H vol-target | -3.00 | -2.41 |  |
| core15/Buy&Hold | -5.60 | -1.76 |  |
| etf11/B&H vol-target | -1.28 | -1.77 |  |
| etf11/Buy&Hold | -1.72 | -1.75 |  |
| etf11/TSMOM(12-1) | -1.68 | -2.34 | -0.57 [-2.32, +1.12] p 0.540 |
| fx15/B&H vol-target | -0.58 | -4.33 |  |
| fx15/Carry | +1.23 | 1.71 | +6.04 [+1.25, +11.02] p 0.015 |
| fx15/TSMOM(12-1) | +1.21 | 0.53 | +4.85 [+0.61, +8.81] p 0.022 |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 60.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 10 cell(s) of 2026-12-17, the session the previous run recorded, moved in this run (columns: core15/AgenticTrader, core15/B&H vol-target, core15/Buy&Hold, etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1), fx15/B&H vol-target, fx15/Carry, fx15/TSMOM(12-1), rf). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
