---
near_miss: "NM-3225"
symbol: "SOLC"
contract: "0xAcf03d45c8DB224a8B78d242D49102767926a764"
detected_at: "2026-12-21T17:20:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/61=1.08 (need >=2)"
margin_diff: -0.918
margin_diff_pct: -45.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.762
max_drawdown_pct: 0.0
chg_30m_pct: 20.762
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.371
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3225 SOLC

Coin: [[SOLC-acf0a764]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/61=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $36,849 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/61=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.762%, max drawdown 0.0%, 30m change 20.762%, first touch neither, hypothetical exit TIME_30M 18.371% → WIN
