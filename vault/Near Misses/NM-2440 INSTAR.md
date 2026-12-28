---
near_miss: "NM-2440"
symbol: "INSTAR"
contract: "0xAbF83c070793a81862286972bC4e40BC973993a0"
detected_at: "2026-12-19T19:20:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/69=1.14 (need >=2)"
margin_diff: -0.855
margin_diff_pct: -42.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.737
max_drawdown_pct: 0.0
chg_30m_pct: 2.737
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.702
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2440 INSTAR

Coin: [[INSTAR-abf893a0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/69=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +199% (need +50..+300), 1h +199% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $40,569 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/69=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.737%, max drawdown 0.0%, 30m change 2.737%, first touch neither, hypothetical exit F6_TIME 0.702% → WIN
