---
near_miss: "NM-3284"
symbol: "Pilly"
contract: "0x504A676c1fbeF252C17882d9C705BDA1786BAc4b"
detected_at: "2026-12-21T21:40:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/82=1.06 (need >=2)"
margin_diff: -0.939
margin_diff_pct: -46.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.373
max_drawdown_pct: -1.356
chg_30m_pct: 2.373
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.346
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3284 Pilly

Coin: [[Pilly-504aac4b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/82=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +214% (need +50..+300), 1h +214% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $40,058 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/82=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.373%, max drawdown -1.356%, 30m change 2.373%, first touch neither, hypothetical exit F6_TIME 0.346% → WIN
