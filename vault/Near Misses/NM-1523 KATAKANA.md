---
near_miss: "NM-1523"
symbol: "KATAKANA"
contract: "0x53b16037D52d1F2C9e8C843340DA77Cd5386648F"
detected_at: "2026-12-17T16:40:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/63=1.17 (need >=2)"
margin_diff: -0.825
margin_diff_pct: -41.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.364
max_drawdown_pct: 0.0
chg_30m_pct: 8.15
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.862
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1523 KATAKANA

Coin: [[KATAKANA-53b1648f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/63=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +152% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $35,596 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/63=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.364%, max drawdown 0.0%, 30m change 8.15%, first touch TP, hypothetical exit TP 23.862% → WIN
