---
near_miss: "NM-3259"
symbol: "Pilly"
contract: "0x085597d5b17df48d0Ac57e605C9aC88F9E591f0E"
detected_at: "2026-12-21T19:56:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/52=1.23 (need >=2)"
margin_diff: -0.769
margin_diff_pct: -38.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.432
max_drawdown_pct: 0.0
chg_30m_pct: 14.432
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.166
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3259 Pilly

Coin: [[Pilly-08551f0e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/52=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $37,415 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/52=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.432%, max drawdown 0.0%, 30m change 14.432%, first touch neither, hypothetical exit TIME_30M 12.166% → WIN
