---
near_miss: "NM-2774"
symbol: "NISEAI"
contract: "0xc1C084E47750310C94D0bCB720AD4b67eF6c4B7E"
detected_at: "2026-12-20T12:37:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/60=1.10 (need >=2)"
margin_diff: -0.9
margin_diff_pct: -45.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.973
max_drawdown_pct: 0.0
chg_30m_pct: 0.973
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.026
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2774 NISEAI

Coin: [[NISEAI-c1c04b7e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/60=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +129% (need +50..+300), 1h +129% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $35,249 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/60=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.973%, max drawdown 0.0%, 30m change 0.973%, first touch neither, hypothetical exit F6_TIME -1.026% → LOSS
