---
near_miss: "NM-3030"
symbol: "MIRIN"
contract: "0x22Dc835556b7EFA39eE496F9A467507D9AB10033"
detected_at: "2026-12-21T04:51:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/63=1.19 (need >=2)"
margin_diff: -0.81
margin_diff_pct: -40.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.345
max_drawdown_pct: 0.0
chg_30m_pct: 16.345
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.041
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3030 MIRIN

Coin: [[MIRIN-22dc0033]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/63=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $37,412 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/63=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.345%, max drawdown 0.0%, 30m change 16.345%, first touch neither, hypothetical exit TIME_30M 14.041% → WIN
