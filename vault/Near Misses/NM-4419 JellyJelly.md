---
near_miss: "NM-4419"
symbol: "JellyJelly"
contract: "0xC8F8cfF3f7679B0811ea195CBfDD0AF3aeCb45e2"
detected_at: "2026-12-24T17:57:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/49=1.41 (need >=2)"
margin_diff: -0.592
margin_diff_pct: -29.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.866
chg_30m_pct: -3.866
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.77
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4419 JellyJelly

Coin: [[JellyJelly-c8f845e2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/49=1.41 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $40,033 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/49=1.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.866%, 30m change -3.866%, first touch neither, hypothetical exit F6_TIME -5.77% → LOSS
