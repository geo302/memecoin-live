---
near_miss: "NM-2005"
symbol: "HIGHER"
contract: "0xF0FE3f3DF6b34553169579f4DF287c58b4CE64D2"
detected_at: "2026-12-18T22:05:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 113/73=1.55 (need >=2)"
margin_diff: -0.452
margin_diff_pct: -22.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.575
max_drawdown_pct: 0.0
chg_30m_pct: 5.575
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.484
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2005 HIGHER

Coin: [[HIGHER-f0fe64d2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 113/73=1.55 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +254% (need +50..+300), 1h +600% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.63 (need >=0.82)
- [[Rule F3]] PASS: liq $26,760 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 113/73=1.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.575%, max drawdown 0.0%, 30m change 5.575%, first touch neither, hypothetical exit F6_TIME 3.484% → WIN
