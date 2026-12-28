---
near_miss: "NM-1719"
symbol: "RoboClaw"
contract: "0x90B6534BF483F6787615Ba53b9CCf0542C891481"
detected_at: "2026-12-18T06:42:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/78=1.06 (need >=2)"
margin_diff: -0.936
margin_diff_pct: -46.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.83
max_drawdown_pct: 0.0
chg_30m_pct: 24.83
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.358
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1719 RoboClaw

Coin: [[RoboClaw-90b61481]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/78=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +145% (need +50..+300), 1h +145% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $33,883 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/78=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.83%, max drawdown 0.0%, 30m change 24.83%, first touch TP, hypothetical exit TP 22.358% → WIN
