---
near_miss: "NM-2149"
symbol: "SPEED"
contract: "0x105fCC3751de41C8e3578d36993F0021649473d6"
detected_at: "2026-12-19T04:56:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/62=1.29 (need >=2)"
margin_diff: -0.71
margin_diff_pct: -35.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.59
max_drawdown_pct: 0.0
chg_30m_pct: 17.59
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.261
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2149 SPEED

Coin: [[SPEED-105f73d6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/62=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +231% (need +50..+300), 1h +231% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $42,902 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/62=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.59%, max drawdown 0.0%, 30m change 17.59%, first touch neither, hypothetical exit TIME_30M 15.261% → WIN
