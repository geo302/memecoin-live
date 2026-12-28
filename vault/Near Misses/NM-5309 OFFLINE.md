---
near_miss: "NM-5309"
symbol: "OFFLINE"
contract: "0x9B173cB47435192D8181717C3e12ED3f74b3d5F5"
detected_at: "2026-12-26T21:51:39-05:00"
failed_check: "F1"
failed_detail: "5m +304% (need +50..+300), 1h +304% (need <= +3500)"
margin_diff: 4.0
margin_diff_pct: 1.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 65.327
max_drawdown_pct: -6.414
chg_30m_pct: 65.327
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.142
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5309 OFFLINE

Coin: [[OFFLINE-9b17d5f5]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +304% (need +50..+300), 1h +304% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +304% (need +50..+300), 1h +304% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $20,606 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 64/26=2.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.91 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 65.327%, max drawdown -6.414%, 30m change 65.327%, first touch TP, hypothetical exit TP 35.142% → WIN
