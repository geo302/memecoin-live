---
near_miss: "NM-2550"
symbol: "fibonacci"
contract: "0x23c8876862b5B7110BBB0e514DB0362156F3651e"
detected_at: "2026-12-20T01:04:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/81=1.11 (need >=2)"
margin_diff: -0.889
margin_diff_pct: -44.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.861
max_drawdown_pct: -2.912
chg_30m_pct: 13.861
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.607
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2550 fibonacci

Coin: [[fibonacci-23c8651e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/81=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $39,972 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/81=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.861%, max drawdown -2.912%, 30m change 13.861%, first touch neither, hypothetical exit TIME_30M 11.607% → WIN
