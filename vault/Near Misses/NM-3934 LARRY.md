---
near_miss: "NM-3934"
symbol: "LARRY"
contract: "0x67AefD66b4D932491C3996dC8C44c603209d4109"
detected_at: "2026-12-23T13:51:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/52=1.15 (need >=2)"
margin_diff: -0.846
margin_diff_pct: -42.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 82.845
max_drawdown_pct: 0.0
chg_30m_pct: 79.765
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.61
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3934 LARRY

Coin: [[LARRY-67ae4109]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/52=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+300), 1h +140% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $35,220 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/52=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 82.845%, max drawdown 0.0%, 30m change 79.765%, first touch TP, hypothetical exit TP 36.61% → WIN
