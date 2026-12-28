---
near_miss: "NM-1612"
symbol: "SAKURA"
contract: "0xC3cA95433533F3F349E96DfF134Ce63E9e65245B"
detected_at: "2026-12-17T22:39:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/49=1.22 (need >=2)"
margin_diff: -0.776
margin_diff_pct: -38.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.865
max_drawdown_pct: 0.0
chg_30m_pct: 10.178
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 7.996
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1612 SAKURA

Coin: [[SAKURA-c3ca245b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/49=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +162% (need +50..+300), 1h +162% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $34,705 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/49=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.865%, max drawdown 0.0%, 30m change 10.178%, first touch neither, hypothetical exit TIME_30M 7.996% → WIN
