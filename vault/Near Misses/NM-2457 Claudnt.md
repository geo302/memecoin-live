---
near_miss: "NM-2457"
symbol: "Claudn't"
contract: "0x78dB2fE96CD1154Bf3EC1dD5115e89598979dabe"
detected_at: "2026-12-19T20:09:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 99/87=1.14 (need >=2)"
margin_diff: -0.862
margin_diff_pct: -43.1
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
# Near miss NM-2457 Claudnt

Coin: [[Claudnt-78dbdabe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 99/87=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +83.32% (need +50..+300), 1h +629% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.30 (need >=0.82)
- [[Rule F3]] PASS: liq $27,474 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 99/87=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
