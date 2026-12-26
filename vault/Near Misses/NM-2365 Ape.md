---
near_miss: "NM-2365"
symbol: "Ape"
contract: "0x080C66d5D8Ee1b1Dc3013A67d16f1C6586E1b4bf"
detected_at: "2026-12-19T15:22:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/61=1.08 (need >=2)"
margin_diff: -0.918
margin_diff_pct: -45.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.87
max_drawdown_pct: 0.0
chg_30m_pct: 15.87
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.575
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2365 Ape

Coin: [[Ape-080cb4bf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/61=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $37,403 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/61=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.87%, max drawdown 0.0%, 30m change 15.87%, first touch neither, hypothetical exit TIME_30M 13.575% → WIN
