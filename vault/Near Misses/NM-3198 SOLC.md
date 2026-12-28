---
near_miss: "NM-3198"
symbol: "SOLC"
contract: "0x483128bdA8d615fd9f04f23d0221A4a22Cf94d45"
detected_at: "2026-12-21T15:47:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/77=0.99 (need >=2)"
margin_diff: -1.013
margin_diff_pct: -50.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.643
max_drawdown_pct: 0.0
chg_30m_pct: 0.643
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.35
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3198 SOLC

Coin: [[SOLC-48314d45]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/77=0.99 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $37,040 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/77=0.99 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.643%, max drawdown 0.0%, 30m change 0.643%, first touch neither, hypothetical exit F6_TIME -1.35% → LOSS
