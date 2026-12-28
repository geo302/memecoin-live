---
near_miss: "NM-0935"
symbol: "DMR"
contract: "0x3eCEE4c58f25c149b951d3F9c7FB642840Ae184D"
detected_at: "2026-12-15T22:40:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/60=1.15 (need >=2)"
margin_diff: -0.85
margin_diff_pct: -42.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.373
max_drawdown_pct: 0.0
chg_30m_pct: 24.373
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.91
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0935 DMR

Coin: [[DMR-3ece184d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/60=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $34,796 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/60=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.373%, max drawdown 0.0%, 30m change 24.373%, first touch TP, hypothetical exit TP 21.91% → WIN
