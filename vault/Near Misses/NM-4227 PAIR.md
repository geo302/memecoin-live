---
near_miss: "NM-4227"
symbol: "PAIR"
contract: "0xeF37c8De2b98Bf879b478E75b63DB598e4CF60AA"
detected_at: "2026-12-24T06:59:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/48=1.19 (need >=2)"
margin_diff: -0.812
margin_diff_pct: -40.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.553
max_drawdown_pct: 0.0
chg_30m_pct: 43.553
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.102
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4227 PAIR

Coin: [[PAIR-ef3760aa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/48=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $37,813 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/48=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.553%, max drawdown 0.0%, 30m change 43.553%, first touch TP, hypothetical exit TP 29.102% → WIN
