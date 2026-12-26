---
near_miss: "NM-2689"
symbol: "BOB"
contract: "0x8388e8bc37317370c169d26b2a47848004A3f64B"
detected_at: "2026-12-20T08:36:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 107/93=1.15 (need >=2)"
margin_diff: -0.849
margin_diff_pct: -42.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.878
max_drawdown_pct: 0.0
chg_30m_pct: 0.878
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.119
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2689 BOB

Coin: [[BOB-8388f64b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 107/93=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +228% (need +50..+300), 1h +228% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] PASS: liq $42,777 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 107/93=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.878%, max drawdown 0.0%, 30m change 0.878%, first touch neither, hypothetical exit F6_TIME -1.119% → LOSS
