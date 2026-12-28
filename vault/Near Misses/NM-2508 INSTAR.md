---
near_miss: "NM-2508"
symbol: "INSTAR"
contract: "0xAB958afbbE7dB74EB1B991cA306CBBD572b582E0"
detected_at: "2026-12-19T22:40:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/68=1.18 (need >=2)"
margin_diff: -0.824
margin_diff_pct: -41.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.432
max_drawdown_pct: -7.547
chg_30m_pct: -7.547
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.378
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2508 INSTAR

Coin: [[INSTAR-ab9582e0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/68=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +201% (need +50..+300), 1h +201% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $40,322 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/68=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.432%, max drawdown -7.547%, 30m change -7.547%, first touch neither, hypothetical exit F6_TIME -9.378% → LOSS
