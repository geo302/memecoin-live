---
near_miss: "NM-4598"
symbol: "HELP"
contract: "0x06eF0097752e4318c6f4B56B4350Ce4a9Aa3f21d"
detected_at: "2026-12-25T04:19:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/58=1.34 (need >=2)"
margin_diff: -0.655
margin_diff_pct: -32.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.254
max_drawdown_pct: 0.0
chg_30m_pct: 19.846
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.473
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4598 HELP

Coin: [[HELP-06eff21d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/58=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +269% (need +50..+300), 1h +269% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $45,965 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/58=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.254%, max drawdown 0.0%, 30m change 19.846%, first touch neither, hypothetical exit TIME_30M 17.473% → WIN
