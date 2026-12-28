---
near_miss: "NM-3374"
symbol: "Pilly"
contract: "0x252dfA9DdD14816Cd9203b75A26554Df7970e2a4"
detected_at: "2026-12-22T02:56:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/60=1.30 (need >=2)"
margin_diff: -0.7
margin_diff_pct: -35.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.233
max_drawdown_pct: 0.0
chg_30m_pct: 20.401
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.773
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3374 Pilly

Coin: [[Pilly-252de2a4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/60=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +211% (need +50..+300), 1h +211% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $38,501 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/60=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.233%, max drawdown 0.0%, 30m change 20.401%, first touch TP, hypothetical exit TP 21.773% → WIN
