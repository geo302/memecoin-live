---
near_miss: "NM-4056"
symbol: "LEAR"
contract: "0x7cD7778c393175e50e80b843676fB00F4f3Fa244"
detected_at: "2026-12-23T21:46:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/42=1.38 (need >=2)"
margin_diff: -0.619
margin_diff_pct: -30.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.526
max_drawdown_pct: 0.0
chg_30m_pct: 17.526
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.199
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4056 LEAR

Coin: [[LEAR-7cd7a244]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/42=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +204% (need +50..+300), 1h +204% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $40,108 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/42=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.526%, max drawdown 0.0%, 30m change 17.526%, first touch neither, hypothetical exit TIME_30M 15.199% → WIN
