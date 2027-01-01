# Forward paper-trading record: 2026-09-29 -> 2026-12-30 (67 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -0.83 | -1.26 | +0.78 [-0.12, +1.96] p 0.134 |
| core15/B&H vol-target | -2.55 | -2.04 |  |
| core15/Buy&Hold | -4.97 | -1.50 |  |
| etf11/B&H vol-target | -2.20 | -2.41 |  |
| etf11/Buy&Hold | -2.78 | -2.37 |  |
| etf11/TSMOM(12-1) | -2.14 | -2.67 | -0.26 [-2.09, +1.67] p 0.782 |
| fx15/B&H vol-target | -0.64 | -4.51 |  |
| fx15/Carry | +1.56 | 2.62 | +7.13 [+2.35, +12.69] p 0.008 |
| fx15/TSMOM(12-1) | +1.74 | 1.14 | +5.65 [+1.61, +9.54] p 0.006 |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 67.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 4 cell(s) of 2026-12-29, the session the previous run recorded, moved in this run (columns: core15/AgenticTrader, etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
