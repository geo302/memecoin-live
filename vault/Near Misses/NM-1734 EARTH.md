---
near_miss: "NM-1734"
symbol: "EARTH"
contract: "0x53B18091b811263fED2D3DaF666a4284dC24ae64"
detected_at: "2026-12-18T07:57:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/95=1.01 (need >=2)"
margin_diff: -0.989
margin_diff_pct: -49.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.4
max_drawdown_pct: -0.067
chg_30m_pct: 7.4
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.273
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1734 EARTH

Coin: [[EARTH-53b1ae64]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/95=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] PASS: liq $35,942 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/95=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.4%, max drawdown -0.067%, 30m change 7.4%, first touch neither, hypothetical exit F6_TIME 5.273% → WIN
