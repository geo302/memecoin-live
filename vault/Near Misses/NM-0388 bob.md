---
near_miss: "NM-0388"
symbol: "bob"
contract: "0xA0967cceba5F11672A45C1071A79c7f0a6066E0A"
detected_at: "2026-12-10T11:55:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 283/314=0.90 (need >=2)"
margin_diff: -1.099
margin_diff_pct: -54.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -15.463
chg_30m_pct: -14.702
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.137
hypothetical_outcome: "LOSS"
smart_wallet_count: 55
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0388 bob

Coin: [[bob-a0966e0a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 283/314=0.90 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+300), 1h +511% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.52 (need >=0.82)
- [[Rule F3]] PASS: liq $25,584 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 283/314=0.90 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -15.463%, 30m change -14.702%, first touch SL, hypothetical exit STOP -17.137% → LOSS
