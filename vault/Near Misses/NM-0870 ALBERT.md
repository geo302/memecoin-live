---
near_miss: "NM-0870"
symbol: "ALBERT"
contract: "0xc255729D5685C21dDc52843e5aA82696bEb33e5A"
detected_at: "2026-12-15T17:24:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/82=1.16 (need >=2)"
margin_diff: -0.841
margin_diff_pct: -42.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.272
max_drawdown_pct: -0.381
chg_30m_pct: -0.109
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.087
hypothetical_outcome: "LOSS"
smart_wallet_count: 4
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0870 ALBERT

Coin: [[ALBERT-c2553e5a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/82=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +249% (need +50..+300), 1h +249% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $39,412 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/82=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.272%, max drawdown -0.381%, 30m change -0.109%, first touch neither, hypothetical exit F6_TIME -2.087% → LOSS
