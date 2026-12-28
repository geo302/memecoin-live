---
near_miss: "NM-4306"
symbol: "KEKIUS"
contract: "0x1dC58c9129Db9D80A891171Ad7C9bE61862c3db8"
detected_at: "2026-12-24T11:35:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/49=1.22 (need >=2)"
margin_diff: -0.776
margin_diff_pct: -38.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 74.506
max_drawdown_pct: 0.0
chg_30m_pct: 74.506
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 71.05
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4306 KEKIUS

Coin: [[KEKIUS-1dc53db8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/49=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $37,367 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/49=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 4.0%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 74.506%, max drawdown 0.0%, 30m change 74.506%, first touch TP, hypothetical exit TP 71.05% → WIN
