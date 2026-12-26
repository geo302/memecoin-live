---
near_miss: "NM-3273"
symbol: "Pilly"
contract: "0x8b87e4A9206b3891F47AD43cf9A8507fD06256B4"
detected_at: "2026-12-21T21:09:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/54=1.30 (need >=2)"
margin_diff: -0.704
margin_diff_pct: -35.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.275
max_drawdown_pct: -3.076
chg_30m_pct: -3.076
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -4.995
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3273 Pilly

Coin: [[Pilly-8b8756b4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/54=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $40,003 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/54=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.275%, max drawdown -3.076%, 30m change -3.076%, first touch neither, hypothetical exit BREAKEVEN -4.995% → LOSS
