---
near_miss: "NM-0670"
symbol: "Bobcoin"
contract: "0xF5B605AF1f4F2473CB862b7919382F21FC7c3A75"
detected_at: "2026-12-13T23:38:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/40=1.93 (need >=2)"
margin_diff: -0.075
margin_diff_pct: -3.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0670 Bobcoin

Coin: [[Bobcoin-f5b63a75]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/40=1.93 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +594% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.28 (need >=0.82)
- [[Rule F3]] PASS: liq $25,163 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/40=1.93 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
