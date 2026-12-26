# Forward paper-trading record: 2026-09-29 -> 2026-12-24 (64 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -0.65 | -1.12 | +0.68 [-0.21, +1.72] p 0.173 |
| core15/B&H vol-target | -2.10 | -1.80 |  |
| core15/Buy&Hold | -3.94 | -1.24 |  |
| etf11/B&H vol-target | -1.35 | -1.80 |  |
| etf11/Buy&Hold | -1.80 | -1.78 |  |
| etf11/TSMOM(12-1) | -1.61 | -2.25 | -0.45 [-2.28, +1.37] p 0.629 |
| fx15/B&H vol-target | -0.71 | -4.67 |  |
| fx15/Carry | +1.40 | 2.18 | +6.85 [+1.95, +12.25] p 0.009 |
| fx15/TSMOM(12-1) | +1.49 | 0.86 | +5.53 [+1.19, +9.49] p 0.006 |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 64.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 3 cell(s) of 2026-12-23, the session the previous run recorded, moved in this run (columns: etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
