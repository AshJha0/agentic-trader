# Forward paper-trading record: 2026-09-29 -> 2026-12-21 (61 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -1.10 | -1.45 | +0.74 [-0.16, +1.84] p 0.144 |
| core15/B&H vol-target | -2.69 | -2.19 |  |
| core15/Buy&Hold | -4.90 | -1.54 |  |
| etf11/B&H vol-target | -1.60 | -2.01 |  |
| etf11/Buy&Hold | -2.04 | -1.95 |  |
| etf11/TSMOM(12-1) | -1.85 | -2.48 | -0.47 [-2.29, +1.28] p 0.607 |
| fx15/B&H vol-target | -0.70 | -4.63 |  |
| fx15/Carry | +1.33 | 2.15 | +6.77 [+1.55, +12.23] p 0.013 |
| fx15/TSMOM(12-1) | +1.43 | 0.87 | +5.50 [+0.98, +9.70] p 0.014 |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 61.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 3 cell(s) of 2026-12-18, the session the previous run recorded, moved in this run (columns: etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
