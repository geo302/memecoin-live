---
near_miss: "NM-1145"
symbol: "BEANIE"
contract: "0x928538589cf6D5D46d1f6d68A954f50Ac1d6Ec0C"
detected_at: "2026-12-16T15:29:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/52=1.13 (need >=2)"
margin_diff: -0.865
margin_diff_pct: -43.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.696
max_drawdown_pct: 0.0
chg_30m_pct: 33.304
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.397
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1145 BEANIE

Coin: [[BEANIE-9285ec0c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/52=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +126% (need +50..+300), 1h +126% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $30,605 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/52=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.696%, max drawdown 0.0%, 30m change 33.304%, first touch TP, hypothetical exit TP 22.397% → WIN
