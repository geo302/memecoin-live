---
near_miss: "NM-3296"
symbol: "Pilly"
contract: "0x6250AF0827CA252Fe4Da9D149A9407dac875207F"
detected_at: "2026-12-21T22:10:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/84=1.06 (need >=2)"
margin_diff: -0.94
margin_diff_pct: -47.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.997
max_drawdown_pct: 0.0
chg_30m_pct: 12.997
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.76
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3296 Pilly

Coin: [[Pilly-6250207f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/84=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +215% (need +50..+300), 1h +215% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.21 (need >=0.82)
- [[Rule F3]] PASS: liq $40,367 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/84=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.997%, max drawdown 0.0%, 30m change 12.997%, first touch neither, hypothetical exit TIME_30M 10.76% → WIN
