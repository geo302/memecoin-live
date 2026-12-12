---
near_miss: "NM-0440"
symbol: "CALYPSO"
contract: "0x66b97A030FAc219234216739eDb85eA67ADB287a"
detected_at: "2026-12-11T20:24:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 478/376=1.27 (need >=2)"
margin_diff: -0.729
margin_diff_pct: -36.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.93
max_drawdown_pct: -24.529
chg_30m_pct: -2.802
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.221
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0440 CALYPSO

Coin: [[CALYPSO-66b9287a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 478/376=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +52.94% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.94 (need >=0.82)
- [[Rule F3]] PASS: liq $49,135 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 478/376=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 14.93%, max drawdown -24.529%, 30m change -2.802%, first touch SL, hypothetical exit STOP -17.221% → LOSS
