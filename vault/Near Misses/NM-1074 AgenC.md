---
near_miss: "NM-1074"
symbol: "AgenC"
contract: "0x8db74eE59432BE629F76c82C63429e7bc8c86da0"
detected_at: "2026-12-16T09:54:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/54=1.13 (need >=2)"
margin_diff: -0.87
margin_diff_pct: -43.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.368
max_drawdown_pct: 0.0
chg_30m_pct: 42.368
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.779
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1074 AgenC

Coin: [[AgenC-8db76da0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/54=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +114% (need +50..+300), 1h +114% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $29,528 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/54=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.368%, max drawdown 0.0%, 30m change 42.368%, first touch TP, hypothetical exit TP 20.779% → WIN
