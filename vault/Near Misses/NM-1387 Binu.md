---
near_miss: "NM-1387"
symbol: "Binu"
contract: "0xc5188c535e1f91b5Cd5d96620af5BdD195F8e227"
detected_at: "2026-12-17T08:23:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/57=1.21 (need >=2)"
margin_diff: -0.789
margin_diff_pct: -39.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.327
max_drawdown_pct: -2.175
chg_30m_pct: 31.327
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.727
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1387 Binu

Coin: [[Binu-c518e227]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/57=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +154% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $34,589 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/57=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.327%, max drawdown -2.175%, 30m change 31.327%, first touch TP, hypothetical exit TP 28.727% → WIN
