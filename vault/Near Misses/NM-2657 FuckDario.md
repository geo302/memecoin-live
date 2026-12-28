---
near_miss: "NM-2657"
symbol: "FuckDario"
contract: "0xe32a37415DF4A7e68515a5642e954c4c8cD747E9"
detected_at: "2026-12-20T06:52:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/60=1.15 (need >=2)"
margin_diff: -0.85
margin_diff_pct: -42.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.026
max_drawdown_pct: 0.0
chg_30m_pct: 18.931
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.576
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2657 FuckDario

Coin: [[FuckDario-e32a47e9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/60=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $38,071 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/60=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.026%, max drawdown 0.0%, 30m change 18.931%, first touch neither, hypothetical exit TIME_30M 16.576% → WIN
