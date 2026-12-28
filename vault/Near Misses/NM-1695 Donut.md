---
near_miss: "NM-1695"
symbol: "Donut"
contract: "0x4d2Cba581C21418dfBFd7EdA57eE28d3CE046638"
detected_at: "2026-12-18T05:05:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/68=1.15 (need >=2)"
margin_diff: -0.853
margin_diff_pct: -42.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.496
max_drawdown_pct: 0.0
chg_30m_pct: 11.496
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.288
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1695 Donut

Coin: [[Donut-4d2c6638]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/68=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +170% (need +50..+300), 1h +170% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $35,172 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/68=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.496%, max drawdown 0.0%, 30m change 11.496%, first touch neither, hypothetical exit TIME_30M 9.288% → WIN
