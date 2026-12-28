---
near_miss: "NM-0642"
symbol: "ANT"
contract: "0x95c45AaF85148aCaB7C2d995e41Bf3Ffc44A6E44"
detected_at: "2026-12-13T13:46:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/54=1.76 (need >=2)"
margin_diff: -0.241
margin_diff_pct: -12.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -6.278
chg_30m_pct: -6.278
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.134
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0642 ANT

Coin: [[ANT-95c46e44]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/54=1.76 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +96.57% (need +50..+300), 1h +615% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.83 (need >=0.82)
- [[Rule F3]] PASS: liq $25,741 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/54=1.76 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -6.278%, 30m change -6.278%, first touch neither, hypothetical exit F6_TIME -8.134% → LOSS
