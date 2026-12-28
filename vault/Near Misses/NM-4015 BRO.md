---
near_miss: "NM-4015"
symbol: "BRO"
contract: "0x270faDBB9b2AEb43cb165f59a751c75207E2c80F"
detected_at: "2026-12-23T18:56:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 123/100=1.23 (need >=2)"
margin_diff: -0.77
margin_diff_pct: -38.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 54
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4015 BRO

Coin: [[BRO-270fc80f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 123/100=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +78.15% (need +50..+300), 1h +314% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.35 (need >=0.82)
- [[Rule F3]] PASS: liq $46,658 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 123/100=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
