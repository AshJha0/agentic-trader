# Forward paper-trading record: 2026-09-29 -> 2026-12-22 (62 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -1.00 | -1.37 | +0.73 [-0.18, +1.79] p 0.142 |
| core15/B&H vol-target | -2.57 | -2.11 |  |
| core15/Buy&Hold | -4.91 | -1.53 |  |
| etf11/B&H vol-target | -1.55 | -1.97 |  |
| etf11/Buy&Hold | -2.01 | -1.93 |  |
| etf11/TSMOM(12-1) | -1.77 | -2.40 | -0.44 [-2.27, +1.43] p 0.642 |
| fx15/B&H vol-target | -0.66 | -4.53 |  |
| fx15/Carry | +1.33 | 2.00 | +6.53 [+1.76, +11.61] p 0.009 |
| fx15/TSMOM(12-1) | +1.34 | 0.68 | +5.21 [+1.07, +9.22] p 0.012 |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 62.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 3 cell(s) of 2026-12-21, the session the previous run recorded, moved in this run (columns: etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
