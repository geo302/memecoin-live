---
near_miss: "NM-4909"
symbol: "BIBLE"
contract: "0xa86e0EadcD424Bf3e7A90AD5CF8c170373884f5E"
detected_at: "2026-12-25T23:23:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/54=1.37 (need >=2)"
margin_diff: -0.63
margin_diff_pct: -31.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.707
max_drawdown_pct: -0.096
chg_30m_pct: 16.707
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.396
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4909 BIBLE

Coin: [[BIBLE-a86e4f5e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/54=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +256% (need +50..+300), 1h +256% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $44,144 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/54=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.707%, max drawdown -0.096%, 30m change 16.707%, first touch neither, hypothetical exit TIME_30M 14.396% → WIN
