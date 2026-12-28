---
near_miss: "NM-0340"
symbol: "CHIPS"
contract: "0xd4B9f973a0323a183405067334b6346999282777"
detected_at: "2026-12-09T12:42:49-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.214
margin_diff_pct: -26.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.436
max_drawdown_pct: 0.0
chg_30m_pct: 10.314
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 8.13
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0340 CHIPS

Coin: [[CHIPS-d4b92777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $20,775 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 82/37=2.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.436%, max drawdown 0.0%, 30m change 10.314%, first touch neither, hypothetical exit TIME_30M 8.13% → WIN
