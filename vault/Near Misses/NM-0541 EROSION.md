---
near_miss: "NM-0541"
symbol: "EROSION"
contract: "0x71C14803D0aEFbf50a8f9aF238305fCc4460482e"
detected_at: "2026-12-12T22:06:40-05:00"
failed_check: "F1"
failed_detail: "5m +393% (need +50..+300), 1h +393% (need <= +3500)"
margin_diff: 93.0
margin_diff_pct: 31.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.799
max_drawdown_pct: 0.0
chg_30m_pct: 10.799
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.605
hypothetical_outcome: "WIN"
smart_wallet_count: 26
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0541 EROSION

Coin: [[EROSION-71c1482e]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +393% (need +50..+300), 1h +393% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +393% (need +50..+300), 1h +393% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $21,240 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 53/26=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.799%, max drawdown 0.0%, 30m change 10.799%, first touch neither, hypothetical exit F6_TIME 8.605% → WIN
