---
near_miss: "NM-4386"
symbol: "Fronke"
contract: "0x47A8C21632f98B75a49FB792d4Bfaa131F61fc87"
detected_at: "2026-12-24T16:19:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/49=1.35 (need >=2)"
margin_diff: -0.653
margin_diff_pct: -32.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -4.504
chg_30m_pct: -4.504
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.395
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4386 Fronke

Coin: [[Fronke-47a8fc87]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/49=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $41,383 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/49=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -4.504%, 30m change -4.504%, first touch neither, hypothetical exit F6_TIME -6.395% → LOSS
