# Forward paper-trading record: 2026-09-29 -> 2026-12-02 (48 sessions, frozen 2026-09-29, rules v0.8.0)

| book / stream | cumulative return % | Sharpe (excess, 260/yr) | vs control: Sharpe difference [95% CI] p |
|:--|--:|--:|:--|
| core15/AgenticTrader | -0.80 | -1.39 | (interval after 60 sessions) |
| core15/B&H vol-target | -1.86 | -2.03 |  |
| core15/Buy&Hold | -3.85 | -1.61 |  |
| etf11/B&H vol-target | -0.98 | -1.65 |  |
| etf11/Buy&Hold | -1.20 | -1.56 |  |
| etf11/TSMOM(12-1) | -1.10 | -2.06 | (interval after 60 sessions) |
| fx15/B&H vol-target | -0.70 | -5.22 |  |
| fx15/Carry | +1.11 | 2.52 | (interval after 60 sessions) |
| fx15/TSMOM(12-1) | +0.98 | 0.56 | (interval after 60 sessions) |

No decision before session 3600 (pre-registered, docs/evaluation/v09_preregistration.md, amendment of 2026-09-29): intervals printed before it are descriptive. Sessions so far: 48.

The ledger is append-only: sessions are added from each run's recomputation and never rewritten; differences between a recomputation and the ledger are logged in revisions.csv and runs.jsonl.

**Same-day revision:** 5 cell(s) of 2026-12-01, the session the previous run recorded, moved in this run (columns: core15/B&H vol-target, core15/Buy&Hold, etf11/B&H vol-target, etf11/Buy&Hold, etf11/TSMOM(12-1)). The bar was probably not final when it was fetched; the ledger keeps the first value, see revisions.csv.
