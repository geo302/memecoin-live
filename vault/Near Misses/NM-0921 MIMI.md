---
near_miss: "NM-0921"
symbol: "MIMI"
contract: "0x277e91B6925A540d3FB8b672D85C5759044882Fc"
detected_at: "2026-12-15T21:32:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/77=1.13 (need >=2)"
margin_diff: -0.87
margin_diff_pct: -43.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.067
max_drawdown_pct: 0.0
chg_30m_pct: 1.83
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.187
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0921 MIMI

Coin: [[MIMI-277e82fc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/77=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $34,432 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/77=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.067%, max drawdown 0.0%, 30m change 1.83%, first touch neither, hypothetical exit F6_TIME -0.187% → LOSS
