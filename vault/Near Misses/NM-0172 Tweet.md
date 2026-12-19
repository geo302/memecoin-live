---
near_miss: "NM-0172"
symbol: "Tweet"
contract: "0xae42F65AeB8a00711A0006B9011AEE3391a76777"
detected_at: "2026-12-06T06:03:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.197
margin_diff_pct: -24.02
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.101
max_drawdown_pct: 0.0
chg_30m_pct: 7.101
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.98
hypothetical_outcome: "WIN"
smart_wallet_count: 54
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0172 Tweet

Coin: [[Tweet-ae426777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +110% (need +50..+300)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $20,631 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 92/43=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.101%, max drawdown 0.0%, 30m change 7.101%, first touch neither, hypothetical exit F6_TIME 4.98% → WIN
