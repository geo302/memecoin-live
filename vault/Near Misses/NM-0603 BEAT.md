---
near_miss: "NM-0603"
symbol: "BEAT"
contract: "0xCc13c02EBef7bfad4f72FC017E1C3eD86cD42577"
detected_at: "2026-12-13T08:03:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/46=1.80 (need >=2)"
margin_diff: -0.196
margin_diff_pct: -9.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -18.294
chg_30m_pct: -4.495
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -19.912
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0603 BEAT

Coin: [[BEAT-cc132577]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/46=1.80 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +61.36% (need +50..+300), 1h +602% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.68 (need >=0.82)
- [[Rule F3]] PASS: liq $25,384 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/46=1.80 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -18.294%, 30m change -4.495%, first touch SL, hypothetical exit STOP -19.912% → LOSS
