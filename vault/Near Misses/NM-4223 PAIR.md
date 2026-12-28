---
near_miss: "NM-4223"
symbol: "PAIR"
contract: "0xaCd394cebB023E90d0621419BD9248eA84968b42"
detected_at: "2026-12-24T06:50:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/69=1.14 (need >=2)"
margin_diff: -0.855
margin_diff_pct: -42.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.278
max_drawdown_pct: 0.0
chg_30m_pct: 23.733
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.719
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4223 PAIR

Coin: [[PAIR-acd38b42]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/69=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $39,651 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/69=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.278%, max drawdown 0.0%, 30m change 23.733%, first touch TP, hypothetical exit TP 26.719% → WIN
