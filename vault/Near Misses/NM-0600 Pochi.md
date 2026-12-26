---
near_miss: "NM-0600"
symbol: "Pochi"
contract: "0xa300627862B5CA1D2655ad85F1BEf7Deb361621C"
detected_at: "2026-12-13T07:42:11-05:00"
failed_check: "F1"
failed_detail: "5m +545% (need +50..+300), 1h +545% (need <= +3500)"
margin_diff: 245.0
margin_diff_pct: 81.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.587
max_drawdown_pct: -1.317
chg_30m_pct: 6.587
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.476
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0600 Pochi

Coin: [[Pochi-a300621c]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +545% (need +50..+300), 1h +545% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +545% (need +50..+300), 1h +545% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $24,395 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 53/26=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.587%, max drawdown -1.317%, 30m change 6.587%, first touch neither, hypothetical exit F6_TIME 4.476% → WIN
