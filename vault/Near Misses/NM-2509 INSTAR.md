---
near_miss: "NM-2509"
symbol: "INSTAR"
contract: "0xE804Bf74611dDeB007bc610826D5eD127C08Bb00"
detected_at: "2026-12-19T22:44:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/88=0.99 (need >=2)"
margin_diff: -1.011
margin_diff_pct: -50.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.1
max_drawdown_pct: 0.0
chg_30m_pct: 4.1
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.038
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2509 INSTAR

Coin: [[INSTAR-e804bb00]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/88=0.99 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +211% (need +50..+300), 1h +211% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $40,985 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/88=0.99 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.1%, max drawdown 0.0%, 30m change 4.1%, first touch neither, hypothetical exit F6_TIME 2.038% → WIN
