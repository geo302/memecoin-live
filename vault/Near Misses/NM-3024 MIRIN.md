---
near_miss: "NM-3024"
symbol: "MIRIN"
contract: "0x8c2Af0D4a5B39767E3cb930ABdB2fB7AB0ED0A11"
detected_at: "2026-12-21T04:19:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/51=1.57 (need >=2)"
margin_diff: -0.431
margin_diff_pct: -21.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3024 MIRIN

Coin: [[MIRIN-8c2a0a11]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/51=1.57 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +641% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $26,604 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/51=1.57 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
