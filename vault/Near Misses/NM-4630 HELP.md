---
near_miss: "NM-4630"
symbol: "HELP"
contract: "0x443481E8866a624f55023F9b2AdDf3330Ccb0A3e"
detected_at: "2026-12-25T06:34:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/83=0.99 (need >=2)"
margin_diff: -1.012
margin_diff_pct: -50.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.745
max_drawdown_pct: 0.0
chg_30m_pct: 0.6
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.392
hypothetical_outcome: "LOSS"
smart_wallet_count: 37
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4630 HELP

Coin: [[HELP-44340a3e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/83=0.99 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $43,945 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/83=0.99 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.745%, max drawdown 0.0%, 30m change 0.6%, first touch neither, hypothetical exit F6_TIME -1.392% → LOSS
