---
near_miss: "NM-0539"
symbol: "BSP"
contract: "0x232bdC0A9c32b7bDF134E9f9e319605A65270Def"
detected_at: "2026-12-12T21:34:53-05:00"
failed_check: "F1"
failed_detail: "5m +501% (need +50..+300), 1h +501% (need <= +3500)"
margin_diff: 201.0
margin_diff_pct: 67.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.995
max_drawdown_pct: -0.215
chg_30m_pct: -0.204
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.18
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0539 BSP

Coin: [[BSP-232b0def]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +501% (need +50..+300), 1h +501% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +501% (need +50..+300), 1h +501% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $23,391 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 61/30=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.995%, max drawdown -0.215%, 30m change -0.204%, first touch neither, hypothetical exit F6_TIME -2.18% → LOSS
