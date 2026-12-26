---
near_miss: "NM-4682"
symbol: "JELLYPAY"
contract: "0xE6D433b17a5F016dA02d418b3d963d27327d3F77"
detected_at: "2026-12-25T09:34:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/74=1.19 (need >=2)"
margin_diff: -0.811
margin_diff_pct: -40.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.747
max_drawdown_pct: -3.423
chg_30m_pct: 4.747
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.672
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4682 JELLYPAY

Coin: [[JELLYPAY-e6d43f77]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/74=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +267% (need +50..+300), 1h +267% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $45,717 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/74=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.747%, max drawdown -3.423%, 30m change 4.747%, first touch neither, hypothetical exit F6_TIME 2.672% → WIN
