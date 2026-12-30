# Forward paper-trading record: 2026-09-29 -> 2026-12-28 (65 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -0.70 | -1.16 | +0.64 [-0.24, +1.72] p 0.205 |
| core15/B&H vol-target | -2.11 | -1.80 |  |
| core15/Buy&Hold | -4.04 | -1.26 |  |
| etf11/B&H vol-target | -1.52 | -1.93 |  |
| etf11/Buy&Hold | -2.02 | -1.91 |  |
| etf11/TSMOM(12-1) | -1.72 | -2.34 | -0.40 [-2.26, +1.44] p 0.666 |
| fx15/B&H vol-target | -0.66 | -4.55 |  |
| fx15/Carry | +1.40 | 2.07 | +6.61 [+2.03, +11.81] p 0.008 |
| fx15/TSMOM(12-1) | +1.37 | 0.63 | +5.18 [+1.23, +8.95] p 0.006 |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 65.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 3 cell(s) of 2026-12-24, the session the previous run recorded, moved in this run (columns: etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
