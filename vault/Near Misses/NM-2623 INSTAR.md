---
near_miss: "NM-2623"
symbol: "INSTAR"
contract: "0xd468019208a36538050A20e973a914cdB1F0835B"
detected_at: "2026-12-20T04:44:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/78=1.14 (need >=2)"
margin_diff: -0.859
margin_diff_pct: -42.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.172
max_drawdown_pct: 0.0
chg_30m_pct: 14.753
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.481
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2623 INSTAR

Coin: [[INSTAR-d468835b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/78=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +219% (need +50..+300), 1h +219% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $41,722 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/78=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.172%, max drawdown 0.0%, 30m change 14.753%, first touch neither, hypothetical exit TIME_30M 12.481% → WIN
