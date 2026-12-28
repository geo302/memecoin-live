---
near_miss: "NM-2499"
symbol: "INSTAR"
contract: "0xE86b0D89eB6aBE3C74285E15a49Cd8ebf0eB316e"
detected_at: "2026-12-19T22:14:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/83=1.12 (need >=2)"
margin_diff: -0.88
margin_diff_pct: -44.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.705
max_drawdown_pct: 0.0
chg_30m_pct: 7.543
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.414
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2499 INSTAR

Coin: [[INSTAR-e86b316e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/83=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +221% (need +50..+300), 1h +221% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $41,479 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/83=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.705%, max drawdown 0.0%, 30m change 7.543%, first touch neither, hypothetical exit F6_TIME 5.414% → WIN
