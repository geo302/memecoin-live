---
near_miss: "NM-0109"
symbol: "PqSaylor"
contract: "0xb280e2a6eca51e5ebd884f4760a93f4dbcc0c777"
detected_at: "2026-12-03T06:23:54-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.30 (need >=0.82)"
margin_diff: -0.522
margin_diff_pct: -63.66
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.032
max_drawdown_pct: 0.0
chg_30m_pct: 5.032
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.952
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0109 PqSaylor

Coin: [[PqSaylor-b280c777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.30 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +120.03% (need +50..+150)
- [[Rule F2]] FAIL: vol1h/liq 0.30 (need >=0.82)
- [[Rule F3]] PASS: liq $37,810 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 85/40=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.032%, max drawdown 0.0%, 30m change 5.032%, first touch neither, hypothetical exit F6_TIME 2.952% → WIN
