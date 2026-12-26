---
near_miss: "NM-2308"
symbol: "VYCKA"
contract: "0xff9dd28d0dbcdfebde4b6452d9d3143dbad6ae7b"
detected_at: "2026-12-19T12:14:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 103/87=1.18 (need >=2)"
margin_diff: -0.816
margin_diff_pct: -40.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.911
max_drawdown_pct: 0.0
chg_30m_pct: 2.911
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.873
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2308 VYCKA

Coin: [[VYCKA-ff9dae7b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 103/87=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +208.01% (need +50..+300), 1h +208.01% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.29 (need >=0.82)
- [[Rule F3]] PASS: liq $36,632 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 103/87=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.911%, max drawdown 0.0%, 30m change 2.911%, first touch neither, hypothetical exit F6_TIME 0.873% → WIN
