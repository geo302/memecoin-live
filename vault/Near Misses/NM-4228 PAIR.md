---
near_miss: "NM-4228"
symbol: "PAIR"
contract: "0xF8204A6e389FF8657B7ABCe27A90F88F3551c3ba"
detected_at: "2026-12-24T07:03:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/64=1.19 (need >=2)"
margin_diff: -0.812
margin_diff_pct: -40.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.324
max_drawdown_pct: 0.0
chg_30m_pct: 29.324
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.763
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4228 PAIR

Coin: [[PAIR-f820c3ba]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/64=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +230% (need +50..+300), 1h +230% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $42,683 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/64=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.324%, max drawdown 0.0%, 30m change 29.324%, first touch TP, hypothetical exit TP 26.763% → WIN
