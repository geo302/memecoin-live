---
near_miss: "NM-0947"
symbol: "Freefall"
contract: "0x1CEF2fd30F249EAc3bC1B11eFEe288050D8c14a8"
detected_at: "2026-12-15T23:34:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/65=1.22 (need >=2)"
margin_diff: -0.785
margin_diff_pct: -39.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.059
max_drawdown_pct: -4.527
chg_30m_pct: -4.527
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.417
hypothetical_outcome: "LOSS"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0947 Freefall

Coin: [[Freefall-1cef14a8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/65=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +222% (need +50..+300), 1h +222% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $37,954 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/65=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.059%, max drawdown -4.527%, 30m change -4.527%, first touch neither, hypothetical exit F6_TIME -6.417% → LOSS
