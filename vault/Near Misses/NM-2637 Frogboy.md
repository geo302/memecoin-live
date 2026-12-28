---
near_miss: "NM-2637"
symbol: "Frogboy"
contract: "0x31fbf6b38d96D4a4B74EaD5637B33A476364eF29"
detected_at: "2026-12-20T05:43:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 97/78=1.24 (need >=2)"
margin_diff: -0.756
margin_diff_pct: -37.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.675
max_drawdown_pct: -2.699
chg_30m_pct: 0.675
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.319
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2637 Frogboy

Coin: [[Frogboy-31fbef29]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 97/78=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +715% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.80 (need >=0.82)
- [[Rule F3]] PASS: liq $29,016 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 97/78=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.675%, max drawdown -2.699%, 30m change 0.675%, first touch neither, hypothetical exit F6_TIME -1.319% → LOSS
