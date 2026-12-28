---
near_miss: "NM-2762"
symbol: "AIDEN"
contract: "0x23D25E21905e97f41BE42A33F97662c6C0EaDA2D"
detected_at: "2026-12-20T12:08:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 136/119=1.14 (need >=2)"
margin_diff: -0.857
margin_diff_pct: -42.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2762 AIDEN

Coin: [[AIDEN-23d2da2d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 136/119=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +278% (need +50..+300), 1h +956% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.29 (need >=0.82)
- [[Rule F3]] PASS: liq $32,639 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 136/119=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
