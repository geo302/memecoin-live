---
near_miss: "NM-3369"
symbol: "Pilly"
contract: "0xcD56496Af4A2658222729a071577e6b1d634bDc9"
detected_at: "2026-12-22T02:37:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/57=1.18 (need >=2)"
margin_diff: -0.825
margin_diff_pct: -41.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.962
max_drawdown_pct: 0.0
chg_30m_pct: 18.962
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.606
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3369 Pilly

Coin: [[Pilly-cd56bdc9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/57=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +154% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $34,853 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/57=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.962%, max drawdown 0.0%, 30m change 18.962%, first touch neither, hypothetical exit TIME_30M 16.606% → WIN
