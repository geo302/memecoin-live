---
near_miss: "NM-1364"
symbol: "Intismeran"
contract: "0xE16ebBF08623a1aA74AC3e720bC9e4ACAc7931F9"
detected_at: "2026-12-17T07:15:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/74=1.12 (need >=2)"
margin_diff: -0.878
margin_diff_pct: -43.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.35
chg_30m_pct: -0.35
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.324
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1364 Intismeran

Coin: [[Intismeran-e16e31f9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/74=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $38,466 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/74=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.35%, 30m change -0.35%, first touch neither, hypothetical exit F6_TIME -2.324% → LOSS
