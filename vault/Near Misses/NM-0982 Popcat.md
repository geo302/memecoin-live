---
near_miss: "NM-0982"
symbol: "Popcat"
contract: "0x93811C9F0cB42acBa42AaA0e31Cf0E91a87eF8A4"
detected_at: "2026-12-16T02:13:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/76=1.21 (need >=2)"
margin_diff: -0.789
margin_diff_pct: -39.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -11.559
chg_30m_pct: -0.301
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.311
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0982 Popcat

Coin: [[Popcat-9381f8a4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/76=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +220% (need +50..+300), 1h +220% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $37,231 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/76=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -11.559%, 30m change -0.301%, first touch SL, hypothetical exit STOP -13.311% → LOSS
