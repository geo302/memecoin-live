---
near_miss: "NM-1452"
symbol: "George"
contract: "0x71C176A826fDA577B482333893EDDb460439b03d"
detected_at: "2026-12-17T12:43:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/68=1.24 (need >=2)"
margin_diff: -0.765
margin_diff_pct: -38.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.246
max_drawdown_pct: 0.0
chg_30m_pct: 15.246
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.964
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1452 George

Coin: [[George-71c1b03d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/68=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $37,984 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/68=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.246%, max drawdown 0.0%, 30m change 15.246%, first touch neither, hypothetical exit TIME_30M 12.964% → WIN
