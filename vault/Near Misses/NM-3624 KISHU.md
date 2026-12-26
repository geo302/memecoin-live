---
near_miss: "NM-3624"
symbol: "KISHU"
contract: "0x635A4DdC1Ff003b1B5c1587c516F0155B09e9caB"
detected_at: "2026-12-22T18:22:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/58=1.31 (need >=2)"
margin_diff: -0.69
margin_diff_pct: -34.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -15.966
chg_30m_pct: -14.905
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.081
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3624 KISHU

Coin: [[KISHU-635a9cab]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/58=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +286% (need +50..+300), 1h +286% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $46,141 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/58=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -15.966%, 30m change -14.905%, first touch SL, hypothetical exit STOP -12.081% → LOSS
