---
near_miss: "NM-2691"
symbol: "BOB"
contract: "0xe7DEF9b3C0a8DF1f2A320a8457D0C27b25364a54"
detected_at: "2026-12-20T08:40:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/95=0.98 (need >=2)"
margin_diff: -1.021
margin_diff_pct: -51.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.484
max_drawdown_pct: 0.0
chg_30m_pct: 13.484
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.237
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2691 BOB

Coin: [[BOB-e7de4a54]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/95=0.98 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $39,333 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/95=0.98 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.484%, max drawdown 0.0%, 30m change 13.484%, first touch neither, hypothetical exit TIME_30M 11.237% → WIN
