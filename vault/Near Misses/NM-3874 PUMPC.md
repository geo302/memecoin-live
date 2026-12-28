---
near_miss: "NM-3874"
symbol: "PUMPC"
contract: "0x091B6fbff0C11e2f0a38Dd33Da3d2B50420D1Fac"
detected_at: "2026-12-23T09:59:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/43=1.49 (need >=2)"
margin_diff: -0.512
margin_diff_pct: -25.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.946
max_drawdown_pct: 0.0
chg_30m_pct: 6.922
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.805
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3874 PUMPC

Coin: [[PUMPC-091b1fac]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/43=1.49 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,613 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/43=1.49 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.946%, max drawdown 0.0%, 30m change 6.922%, first touch neither, hypothetical exit F6_TIME 4.805% → WIN
