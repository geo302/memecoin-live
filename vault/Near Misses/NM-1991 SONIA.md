---
near_miss: "NM-1991"
symbol: "SONIA"
contract: "0xb2E231F9Ddf3B4c84391498b66C216542FA157D2"
detected_at: "2026-12-18T21:23:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/68=1.24 (need >=2)"
margin_diff: -0.765
margin_diff_pct: -38.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.689
max_drawdown_pct: -8.353
chg_30m_pct: 8.689
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.537
hypothetical_outcome: "WIN"
smart_wallet_count: 35
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1991 SONIA

Coin: [[SONIA-b2e257d2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/68=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +255% (need +50..+300), 1h +255% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $44,253 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/68=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.689%, max drawdown -8.353%, 30m change 8.689%, first touch neither, hypothetical exit F6_TIME 6.537% → WIN
