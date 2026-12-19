---
near_miss: "NM-1457"
symbol: "Baldwin"
contract: "0x811FAFfF4dbCc7e1A2e3b126c4C90c400cd53c0e"
detected_at: "2026-12-17T12:54:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/53=1.66 (need >=2)"
margin_diff: -0.34
margin_diff_pct: -17.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.477
max_drawdown_pct: -6.464
chg_30m_pct: 1.477
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.532
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1457 Baldwin

Coin: [[Baldwin-811f3c0e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/53=1.66 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +289% (need +50..+300), 1h +588% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.55 (need >=0.82)
- [[Rule F3]] PASS: liq $25,446 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/53=1.66 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.87 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.477%, max drawdown -6.464%, 30m change 1.477%, first touch neither, hypothetical exit F6_TIME -0.532% → LOSS
