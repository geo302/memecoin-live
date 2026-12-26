---
near_miss: "NM-1850"
symbol: "WALTER"
contract: "0x143b5416A71077b31A922822E7eb70Dd6ee2412E"
detected_at: "2026-12-18T14:15:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/55=1.60 (need >=2)"
margin_diff: -0.4
margin_diff_pct: -20.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -6.989
chg_30m_pct: -0.518
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.488
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1850 WALTER

Coin: [[WALTER-143b412e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/55=1.60 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +138% (need +50..+300), 1h +631% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.55 (need >=0.82)
- [[Rule F3]] PASS: liq $26,361 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/55=1.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -6.989%, 30m change -0.518%, first touch neither, hypothetical exit F6_TIME -2.488% → LOSS
