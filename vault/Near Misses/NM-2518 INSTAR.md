---
near_miss: "NM-2518"
symbol: "INSTAR"
contract: "0xd3E92492f3c17B212D5152FdB1Cd0fB2bfb56dC2"
detected_at: "2026-12-19T23:15:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/95=0.98 (need >=2)"
margin_diff: -1.021
margin_diff_pct: -51.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.679
max_drawdown_pct: 0.0
chg_30m_pct: 18.679
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.329
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2518 INSTAR

Coin: [[INSTAR-d3e96dc2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/95=0.98 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.18 (need >=0.82)
- [[Rule F3]] PASS: liq $38,451 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/95=0.98 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.679%, max drawdown 0.0%, 30m change 18.679%, first touch neither, hypothetical exit TIME_30M 16.329% → WIN
