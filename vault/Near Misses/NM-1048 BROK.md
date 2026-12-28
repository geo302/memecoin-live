---
near_miss: "NM-1048"
symbol: "BROK"
contract: "0x5361f9B6785e54c4f9cA063d2d4e9d0A11eF9637"
detected_at: "2026-12-16T07:37:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/57=1.25 (need >=2)"
margin_diff: -0.754
margin_diff_pct: -37.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.606
max_drawdown_pct: 0.0
chg_30m_pct: 2.606
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.574
hypothetical_outcome: "WIN"
smart_wallet_count: 13
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1048 BROK

Coin: [[BROK-53619637]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/57=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $34,313 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/57=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.606%, max drawdown 0.0%, 30m change 2.606%, first touch neither, hypothetical exit F6_TIME 0.574% → WIN
