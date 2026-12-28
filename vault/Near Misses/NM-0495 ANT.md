---
near_miss: "NM-0495"
symbol: "ANT"
contract: "0x714646DBc067B84BF0c0814707509B4D5997220a"
detected_at: "2026-12-12T15:04:38-05:00"
failed_check: "F1"
failed_detail: "5m +348% (need +50..+300), 1h +348% (need <= +3500)"
margin_diff: 48.0
margin_diff_pct: 16.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.1
max_drawdown_pct: 0.0
chg_30m_pct: 36.612
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.346
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0495 ANT

Coin: [[ANT-7146220a]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +348% (need +50..+300), 1h +348% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +348% (need +50..+300), 1h +348% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $20,134 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 50/24=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.1%, max drawdown 0.0%, 30m change 36.612%, first touch TP, hypothetical exit TP 36.346% → WIN
