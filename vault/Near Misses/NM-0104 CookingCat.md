---
near_miss: "NM-0104"
symbol: "CookingCat"
contract: "0x77f82c536f5aE7721dC49535910C2A43dFF1C293"
detected_at: "2026-12-02T13:59:48-05:00"
failed_check: "F1"
failed_detail: "5m +287% (need +50..+150)"
margin_diff: 137.0
margin_diff_pct: 91.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 82.508
max_drawdown_pct: -1.237
chg_30m_pct: 82.508
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.796
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0104 CookingCat

Coin: [[CookingCat-77f8c293]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +287% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +287% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $52,185 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 84/38=2.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 82.508%, max drawdown -1.237%, 30m change 82.508%, first touch TP, hypothetical exit TP 19.796% → WIN
