---
near_miss: "NM-2969"
symbol: "SOLC"
contract: "0xc9C42f2604B8B4BAcFA344Ab7Ebd420fe15665d0"
detected_at: "2026-12-20T23:13:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/55=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.598
max_drawdown_pct: 0.0
chg_30m_pct: 34.598
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.933
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2969 SOLC

Coin: [[SOLC-c9c465d0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/55=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +133% (need +50..+300), 1h +133% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $34,525 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/55=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.598%, max drawdown 0.0%, 30m change 34.598%, first touch TP, hypothetical exit TP 31.933% → WIN
