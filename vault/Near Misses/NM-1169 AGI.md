---
near_miss: "NM-1169"
symbol: "AGI"
contract: "0x3A1325EDcaaf83492E50fc44236EAb84d3513b3e"
detected_at: "2026-12-16T17:39:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/62=1.21 (need >=2)"
margin_diff: -0.79
margin_diff_pct: -39.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.264
max_drawdown_pct: 0.0
chg_30m_pct: 8.624
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.473
hypothetical_outcome: "WIN"
smart_wallet_count: 40
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1169 AGI

Coin: [[AGI-3a133b3e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/62=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $33,877 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/62=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.264%, max drawdown 0.0%, 30m change 8.624%, first touch neither, hypothetical exit F6_TIME 6.473% → WIN
