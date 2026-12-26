---
near_miss: "NM-1386"
symbol: "PAWN"
contract: "0xBc880877b869F2d6E0C9465f2Bd2E1405752AB4e"
detected_at: "2026-12-17T08:13:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/66=1.18 (need >=2)"
margin_diff: -0.818
margin_diff_pct: -40.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.615
max_drawdown_pct: 0.0
chg_30m_pct: 23.615
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.167
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1386 PAWN

Coin: [[PAWN-bc88ab4e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/66=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $36,261 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/66=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.615%, max drawdown 0.0%, 30m change 23.615%, first touch TP, hypothetical exit TP 21.167% → WIN
