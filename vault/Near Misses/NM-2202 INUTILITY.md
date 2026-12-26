---
near_miss: "NM-2202"
symbol: "INUTILITY"
contract: "0xBEc7bdCe56ccE11655c0345AB0428A7B844e0192"
detected_at: "2026-12-19T07:23:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/57=1.16 (need >=2)"
margin_diff: -0.842
margin_diff_pct: -42.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.56
max_drawdown_pct: -6.53
chg_30m_pct: 0.56
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.432
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2202 INUTILITY

Coin: [[INUTILITY-bec70192]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/57=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $38,869 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/57=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.56%, max drawdown -6.53%, 30m change 0.56%, first touch neither, hypothetical exit F6_TIME -1.432% → LOSS
