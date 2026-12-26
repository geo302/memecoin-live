---
near_miss: "NM-3979"
symbol: "GPRO"
contract: "0xBA43cb3819487667996c24F8B9ac7C897bA9bF12"
detected_at: "2026-12-23T16:45:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/61=1.05 (need >=2)"
margin_diff: -0.951
margin_diff_pct: -47.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 55.841
max_drawdown_pct: 0.0
chg_30m_pct: 55.841
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 52.755
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3979 GPRO

Coin: [[GPRO-ba43bf12]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/61=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $35,257 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/61=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 55.841%, max drawdown 0.0%, 30m change 55.841%, first touch TP, hypothetical exit TP 52.755% → WIN
