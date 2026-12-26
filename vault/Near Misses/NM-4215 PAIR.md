---
near_miss: "NM-4215"
symbol: "PAIR"
contract: "0xFBC970516db5F9dA473fC36C2fC3ff62DB3A82B3"
detected_at: "2026-12-24T06:19:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/54=1.26 (need >=2)"
margin_diff: -0.741
margin_diff_pct: -37.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.537
max_drawdown_pct: 0.0
chg_30m_pct: 42.537
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.63
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4215 PAIR

Coin: [[PAIR-fbc982b3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/54=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +166% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $38,339 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/54=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.537%, max drawdown 0.0%, 30m change 42.537%, first touch TP, hypothetical exit TP 21.63% → WIN
