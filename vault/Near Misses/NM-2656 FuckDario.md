---
near_miss: "NM-2656"
symbol: "FuckDario"
contract: "0xCD4111B5b12e0F51796F9Bc0E6170622Fc03BA6B"
detected_at: "2026-12-20T06:46:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/68=1.10 (need >=2)"
margin_diff: -0.897
margin_diff_pct: -44.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.715
max_drawdown_pct: 0.0
chg_30m_pct: 23.715
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.265
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2656 FuckDario

Coin: [[FuckDario-cd41ba6b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/68=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $38,831 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/68=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.715%, max drawdown 0.0%, 30m change 23.715%, first touch TP, hypothetical exit TP 21.265% → WIN
