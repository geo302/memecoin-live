---
near_miss: "NM-1714"
symbol: "RoboClaw"
contract: "0xf72b37e65beeCB568FA0fd842245d236cba4786B"
detected_at: "2026-12-18T06:27:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/71=1.21 (need >=2)"
margin_diff: -0.789
margin_diff_pct: -39.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.497
chg_30m_pct: -3.497
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.407
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1714 RoboClaw

Coin: [[RoboClaw-f72b786b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/71=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $35,222 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/71=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.57 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.497%, 30m change -3.497%, first touch neither, hypothetical exit F6_TIME -5.407% → LOSS
