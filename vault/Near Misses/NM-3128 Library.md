---
near_miss: "NM-3128"
symbol: "Library"
contract: "0xf8888717d9B4A48A7a389E3F982A381FE1fE7E9A"
detected_at: "2026-12-21T11:23:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/68=1.01 (need >=2)"
margin_diff: -0.985
margin_diff_pct: -49.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.69
max_drawdown_pct: 0.0
chg_30m_pct: 53.69
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 47.325
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3128 Library

Coin: [[Library-f8887e9a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/68=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $34,381 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/68=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 53.69%, max drawdown 0.0%, 30m change 53.69%, first touch TP, hypothetical exit TP 47.325% → WIN
