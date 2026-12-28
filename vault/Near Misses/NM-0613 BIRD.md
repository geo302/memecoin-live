---
near_miss: "NM-0613"
symbol: "BIRD"
contract: "0x3bE49796DCE10Cc7Ae40d95c7892279ccDa21B56"
detected_at: "2026-12-13T09:23:45-05:00"
failed_check: "F1"
failed_detail: "5m +448% (need +50..+300), 1h +448% (need <= +3500)"
margin_diff: 148.0
margin_diff_pct: 49.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0613 BIRD

Coin: [[BIRD-3be41b56]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +448% (need +50..+300), 1h +448% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +448% (need +50..+300), 1h +448% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $22,530 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/33=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
