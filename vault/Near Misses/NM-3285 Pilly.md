---
near_miss: "NM-3285"
symbol: "Pilly"
contract: "0x7BA39CD958513B932C72ffbD95EAeA68B31DDfc4"
detected_at: "2026-12-21T21:43:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/51=1.16 (need >=2)"
margin_diff: -0.843
margin_diff_pct: -42.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 49.529
max_drawdown_pct: 0.0
chg_30m_pct: 49.529
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.264
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3285 Pilly

Coin: [[Pilly-7ba3dfc4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/51=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +145% (need +50..+300), 1h +145% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $35,345 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/51=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 49.529%, max drawdown 0.0%, 30m change 49.529%, first touch TP, hypothetical exit TP 38.264% → WIN
