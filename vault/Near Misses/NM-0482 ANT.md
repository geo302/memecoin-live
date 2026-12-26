---
near_miss: "NM-0482"
symbol: "ANT"
contract: "0xcF3c27Bb42759b8329C4477E0204B9213018dB7B"
detected_at: "2026-12-12T13:31:10-05:00"
failed_check: "F1"
failed_detail: "5m +371% (need +50..+300), 1h +371% (need <= +3500)"
margin_diff: 71.0
margin_diff_pct: 23.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.471
max_drawdown_pct: 0.0
chg_30m_pct: 33.292
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.774
hypothetical_outcome: "WIN"
smart_wallet_count: 8
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0482 ANT

Coin: [[ANT-cf3cdb7b]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +371% (need +50..+300), 1h +371% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +371% (need +50..+300), 1h +371% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $20,588 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 53/26=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.471%, max drawdown 0.0%, 30m change 33.292%, first touch TP, hypothetical exit TP 30.774% → WIN
