---
near_miss: "NM-1649"
symbol: "Decider"
contract: "0x8F3Ce14aEe55c101135Ac09d8722d10ce1fb2e74"
detected_at: "2026-12-18T01:35:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/68=1.09 (need >=2)"
margin_diff: -0.912
margin_diff_pct: -45.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.485
max_drawdown_pct: 0.0
chg_30m_pct: 18.485
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.138
hypothetical_outcome: "WIN"
smart_wallet_count: 16
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1649 Decider

Coin: [[Decider-8f3c2e74]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/68=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +124% (need +50..+300), 1h +124% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $32,145 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/68=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.485%, max drawdown 0.0%, 30m change 18.485%, first touch neither, hypothetical exit TIME_30M 16.138% → WIN
