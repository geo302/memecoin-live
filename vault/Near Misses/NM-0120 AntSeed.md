---
near_miss: "NM-0120"
symbol: "AntSeed"
contract: "0xF3D84AF5455B8c742428DA37Ef9a7964FF39Db07"
detected_at: "2026-12-03T23:23:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 234/166=1.41 (need >=2)"
margin_diff: -0.59
margin_diff_pct: -29.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.365
max_drawdown_pct: -20.534
chg_30m_pct: 13.582
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.801
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0120 AntSeed

Coin: [[AntSeed-f3d8db07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 234/166=1.41 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +54.77% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 2.26 (need >=0.82)
- [[Rule F3]] PASS: liq $43,611 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 234/166=1.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 44.365%, max drawdown -20.534%, 30m change 13.582%, first touch SL, hypothetical exit STOP -14.801% → LOSS
