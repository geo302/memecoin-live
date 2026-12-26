---
near_miss: "NM-4155"
symbol: "curveball"
contract: "0xfB1E1d396D32d25A5646ffb629e3Ebaa9ffA903a"
detected_at: "2026-12-24T03:12:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 124/87=1.43 (need >=2)"
margin_diff: -0.575
margin_diff_pct: -28.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4155 curveball

Coin: [[curveball-fb1e903a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 124/87=1.43 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +517% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.51 (need >=0.82)
- [[Rule F3]] PASS: liq $25,173 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 124/87=1.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
