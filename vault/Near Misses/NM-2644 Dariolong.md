---
near_miss: "NM-2644"
symbol: "Dariolong"
contract: "0xB4754A50B02f41A217A923b876f33D312A5e9092"
detected_at: "2026-12-20T06:06:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 143/125=1.14 (need >=2)"
margin_diff: -0.856
margin_diff_pct: -42.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.33
max_drawdown_pct: -3.846
chg_30m_pct: -3.846
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.75
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2644 Dariolong

Coin: [[Dariolong-b4759092]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 143/125=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +288% (need +50..+300), 1h +1016% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.68 (need >=0.82)
- [[Rule F3]] PASS: liq $33,568 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 143/125=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.97 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.33%, max drawdown -3.846%, 30m change -3.846%, first touch neither, hypothetical exit F6_TIME -5.75% → LOSS
