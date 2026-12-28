---
near_miss: "NM-3571"
symbol: "PQC"
contract: "0xc96C83C032f46D298452c8ECCE61457CEdBc1128"
detected_at: "2026-12-22T15:02:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/55=1.27 (need >=2)"
margin_diff: -0.727
margin_diff_pct: -36.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.966
max_drawdown_pct: 0.0
chg_30m_pct: 23.966
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.511
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3571 PQC

Coin: [[PQC-c96c1128]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/55=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +234% (need +50..+300), 1h +234% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $40,742 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/55=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.966%, max drawdown 0.0%, 30m change 23.966%, first touch TP, hypothetical exit TP 21.511% → WIN
