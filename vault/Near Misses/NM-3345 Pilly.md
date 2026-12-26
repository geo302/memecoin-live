---
near_miss: "NM-3345"
symbol: "Pilly"
contract: "0xE646a47547E70E404C642e9017DFA952cB884b92"
detected_at: "2026-12-22T01:06:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/57=1.19 (need >=2)"
margin_diff: -0.807
margin_diff_pct: -40.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.649
max_drawdown_pct: 0.0
chg_30m_pct: 26.649
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.141
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3345 Pilly

Coin: [[Pilly-e6464b92]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/57=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $36,551 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/57=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.649%, max drawdown 0.0%, 30m change 26.649%, first touch TP, hypothetical exit TP 24.141% → WIN
