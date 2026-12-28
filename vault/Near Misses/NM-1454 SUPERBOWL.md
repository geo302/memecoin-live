---
near_miss: "NM-1454"
symbol: "SUPERBOWL"
contract: "0x2553e47B60493D1993850f5a5455d1b5D2A99409"
detected_at: "2026-12-17T12:47:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/51=1.71 (need >=2)"
margin_diff: -0.294
margin_diff_pct: -14.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.388
max_drawdown_pct: 0.0
chg_30m_pct: 8.388
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.242
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1454 SUPERBOWL

Coin: [[SUPERBOWL-25539409]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/51=1.71 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +249% (need +50..+300), 1h +574% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.41 (need >=0.82)
- [[Rule F3]] PASS: liq $25,197 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/51=1.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.388%, max drawdown 0.0%, 30m change 8.388%, first touch neither, hypothetical exit F6_TIME 6.242% → WIN
