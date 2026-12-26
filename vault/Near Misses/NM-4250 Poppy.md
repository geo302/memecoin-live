---
near_miss: "NM-4250"
symbol: "Poppy"
contract: "0xf7138230088DD04dd53FFA43B1B3478f4d53D837"
detected_at: "2026-12-24T08:07:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/74=1.22 (need >=2)"
margin_diff: -0.784
margin_diff_pct: -39.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.826
max_drawdown_pct: 0.0
chg_30m_pct: 3.826
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.77
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4250 Poppy

Coin: [[Poppy-f713d837]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/74=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +284% (need +50..+300), 1h +284% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $46,349 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/74=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.826%, max drawdown 0.0%, 30m change 3.826%, first touch neither, hypothetical exit F6_TIME 1.77% → WIN
