---
near_miss: "NM-1942"
symbol: "Conductors"
contract: "0xD59746271152603e377032419566F2ad6154263a"
detected_at: "2026-12-18T18:49:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/49=1.59 (need >=2)"
margin_diff: -0.408
margin_diff_pct: -20.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1942 Conductors

Coin: [[Conductors-d597263a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/49=1.59 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +103% (need +50..+300), 1h +618% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.25 (need >=0.82)
- [[Rule F3]] PASS: liq $26,447 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/49=1.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
