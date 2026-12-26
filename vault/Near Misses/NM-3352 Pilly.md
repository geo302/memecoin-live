---
near_miss: "NM-3352"
symbol: "Pilly"
contract: "0xCF6f86940282a4a13F8dBC5EF4E66e77Bcb6F3b2"
detected_at: "2026-12-22T01:34:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 102/78=1.31 (need >=2)"
margin_diff: -0.692
margin_diff_pct: -34.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.322
chg_30m_pct: -0.322
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.296
hypothetical_outcome: "LOSS"
smart_wallet_count: 43
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3352 Pilly

Coin: [[Pilly-cf6ff3b2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 102/78=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +223% (need +50..+300), 1h +223% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $40,473 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 102/78=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.322%, 30m change -0.322%, first touch neither, hypothetical exit F6_TIME -2.296% → LOSS
