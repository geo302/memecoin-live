---
near_miss: "NM-2359"
symbol: "INSTAR"
contract: "0x67Cae2e9F0eb7beAB291CF3808A7Fd3634Eb8012"
detected_at: "2026-12-19T15:07:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 151/122=1.24 (need >=2)"
margin_diff: -0.762
margin_diff_pct: -38.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2359 INSTAR

Coin: [[INSTAR-67ca8012]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 151/122=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +267% (need +50..+300), 1h +1007% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.66 (need >=0.82)
- [[Rule F3]] PASS: liq $33,376 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 151/122=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
