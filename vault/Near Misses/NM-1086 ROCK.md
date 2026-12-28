---
near_miss: "NM-1086"
symbol: "ROCK"
contract: "0x2dACcBc08457C2c0ca42D212f73c7DdB18D0FE82"
detected_at: "2026-12-16T11:04:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 105/87=1.21 (need >=2)"
margin_diff: -0.793
margin_diff_pct: -39.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.099
chg_30m_pct: -0.28
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.255
hypothetical_outcome: "LOSS"
smart_wallet_count: 20
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1086 ROCK

Coin: [[ROCK-2dacfe82]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 105/87=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $33,633 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 105/87=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.099%, 30m change -0.28%, first touch neither, hypothetical exit F6_TIME -2.255% → LOSS
