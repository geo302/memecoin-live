---
near_miss: "NM-4594"
symbol: "HELP"
contract: "0x4Ae091f7cCC67FF8DE67C72F882f5E39f68cbb81"
detected_at: "2026-12-25T04:07:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/60=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.698
max_drawdown_pct: 0.0
chg_30m_pct: 1.698
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.316
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4594 HELP

Coin: [[HELP-4ae0bb81]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/60=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +284% (need +50..+300), 1h +284% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $46,903 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/60=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.698%, max drawdown 0.0%, 30m change 1.698%, first touch neither, hypothetical exit F6_TIME -0.316% → LOSS
