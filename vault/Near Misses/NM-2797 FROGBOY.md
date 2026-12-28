---
near_miss: "NM-2797"
symbol: "FROGBOY"
contract: "0x4f549f67f531C0b24A67776Ca865CBff9da7fAD4"
detected_at: "2026-12-20T13:38:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 164/138=1.19 (need >=2)"
margin_diff: -0.812
margin_diff_pct: -40.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.173
chg_30m_pct: -1.173
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.13
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2797 FROGBOY

Coin: [[FROGBOY-4f54fad4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 164/138=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +1052% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.97 (need >=0.82)
- [[Rule F3]] PASS: liq $34,043 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 164/138=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.173%, 30m change -1.173%, first touch neither, hypothetical exit F6_TIME -3.13% → LOSS
