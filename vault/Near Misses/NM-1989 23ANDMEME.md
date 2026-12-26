---
near_miss: "NM-1989"
symbol: "23ANDMEME"
contract: "0x2Aca8C20953D2460C7c7329A39896f70e8B7c8FB"
detected_at: "2026-12-18T21:15:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/54=1.72 (need >=2)"
margin_diff: -0.278
margin_diff_pct: -13.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.835
max_drawdown_pct: -0.989
chg_30m_pct: -0.989
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.95
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1989 23ANDMEME

Coin: [[23ANDMEME-2acac8fb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/54=1.72 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +574% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.71 (need >=0.82)
- [[Rule F3]] PASS: liq $26,441 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/54=1.72 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.835%, max drawdown -0.989%, 30m change -0.989%, first touch neither, hypothetical exit F6_TIME -2.95% → LOSS
