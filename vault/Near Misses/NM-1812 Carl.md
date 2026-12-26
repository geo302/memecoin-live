---
near_miss: "NM-1812"
symbol: "Carl"
contract: "0x5c9330A2A87A8C2d4132008a81B8563D2A7Fd86c"
detected_at: "2026-12-18T12:20:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/77=1.23 (need >=2)"
margin_diff: -0.766
margin_diff_pct: -38.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.26
max_drawdown_pct: 0.0
chg_30m_pct: 7.26
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.136
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1812 Carl

Coin: [[Carl-5c93d86c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/77=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.19 (need >=0.82)
- [[Rule F3]] PASS: liq $37,659 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/77=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.26%, max drawdown 0.0%, 30m change 7.26%, first touch neither, hypothetical exit F6_TIME 5.136% → WIN
