---
near_miss: "NM-3278"
symbol: "Pilly"
contract: "0x50Dd1f4239E75f23A62EF53f1F32Df6a70ea38f3"
detected_at: "2026-12-21T21:25:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/69=1.07 (need >=2)"
margin_diff: -0.928
margin_diff_pct: -46.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.97
max_drawdown_pct: 0.0
chg_30m_pct: 0.97
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.03
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3278 Pilly

Coin: [[Pilly-50dd38f3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/69=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +213% (need +50..+300), 1h +213% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $39,682 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/69=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.97%, max drawdown 0.0%, 30m change 0.97%, first touch neither, hypothetical exit F6_TIME -1.03% → LOSS
