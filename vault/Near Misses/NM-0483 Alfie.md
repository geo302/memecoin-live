---
near_miss: "NM-0483"
symbol: "Alfie"
contract: "0xe994140378adCf3A00b5840B3bB901e532b88E7b"
detected_at: "2026-12-12T13:43:02-05:00"
failed_check: "F1"
failed_detail: "5m +484% (need +50..+300), 1h +484% (need <= +3500)"
margin_diff: 184.0
margin_diff_pct: 61.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.484
max_drawdown_pct: -2.624
chg_30m_pct: 6.205
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.102
hypothetical_outcome: "WIN"
smart_wallet_count: 16
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0483 Alfie

Coin: [[Alfie-e9948e7b]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +484% (need +50..+300), 1h +484% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +484% (need +50..+300), 1h +484% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $22,935 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 64/31=2.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.484%, max drawdown -2.624%, 30m change 6.205%, first touch neither, hypothetical exit F6_TIME 4.102% → WIN
