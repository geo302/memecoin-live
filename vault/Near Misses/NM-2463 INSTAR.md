---
near_miss: "NM-2463"
symbol: "INSTAR"
contract: "0x03111501F09dE4C5C77C95d2cDcAe841F0FbfDbb"
detected_at: "2026-12-19T20:20:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/69=1.17 (need >=2)"
margin_diff: -0.826
margin_diff_pct: -41.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.048
max_drawdown_pct: 0.0
chg_30m_pct: 13.569
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.32
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2463 INSTAR

Coin: [[INSTAR-0311fdbb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/69=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $38,228 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/69=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.048%, max drawdown 0.0%, 30m change 13.569%, first touch neither, hypothetical exit TIME_30M 11.32% → WIN
