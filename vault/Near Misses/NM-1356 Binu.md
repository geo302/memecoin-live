---
near_miss: "NM-1356"
symbol: "Binu"
contract: "0x76930C44CFb7d1743Cb891fB37436Db7AB69416D"
detected_at: "2026-12-17T06:45:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 106/82=1.29 (need >=2)"
margin_diff: -0.707
margin_diff_pct: -35.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.624
max_drawdown_pct: 0.0
chg_30m_pct: 1.626
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.386
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1356 Binu

Coin: [[Binu-7693416d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 106/82=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +266% (need +50..+300), 1h +266% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $41,154 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 106/82=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.624%, max drawdown 0.0%, 30m change 1.626%, first touch neither, hypothetical exit F6_TIME -0.386% → LOSS
