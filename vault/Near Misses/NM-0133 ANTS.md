---
near_miss: "NM-0133"
symbol: "ANTS"
contract: "0x25157582E96bc70344B92c402e29f5196e1C47d9"
detected_at: "2026-12-04T12:43:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 867/461=1.88 (need >=2)"
margin_diff: -0.119
margin_diff_pct: -5.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 282.46
max_drawdown_pct: 0.0
chg_30m_pct: 90.406
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.52
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0133 ANTS

Coin: [[ANTS-251547d9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 867/461=1.88 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +82.41% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 8.32 (need >=0.82)
- [[Rule F3]] PASS: liq $30,966 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 867/461=1.88 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 282.46%, max drawdown 0.0%, 30m change 90.406%, first touch TP, hypothetical exit TP 23.52% → WIN
