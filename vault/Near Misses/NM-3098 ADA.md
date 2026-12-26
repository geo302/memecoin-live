---
near_miss: "NM-3098"
symbol: "ADA"
contract: "0xdE8b963f9dd88A1Eb0750B731f353A08d9165453"
detected_at: "2026-12-21T09:25:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/78=1.14 (need >=2)"
margin_diff: -0.859
margin_diff_pct: -42.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.646
max_drawdown_pct: 0.0
chg_30m_pct: 15.646
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.356
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3098 ADA

Coin: [[ADA-de8b5453]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/78=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $38,063 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/78=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.646%, max drawdown 0.0%, 30m change 15.646%, first touch neither, hypothetical exit TIME_30M 13.356% → WIN
