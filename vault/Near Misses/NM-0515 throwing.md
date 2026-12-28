---
near_miss: "NM-0515"
symbol: "throwing"
contract: "0x4BCd302977789ec813D230276e7861A1f317ceed"
detected_at: "2026-12-12T18:07:02-05:00"
failed_check: "F1"
failed_detail: "5m +486% (need +50..+300), 1h +486% (need <= +3500)"
margin_diff: 186.0
margin_diff_pct: 62.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.819
max_drawdown_pct: -1.039
chg_30m_pct: 4.819
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.744
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0515 throwing

Coin: [[throwing-4bcdceed]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +486% (need +50..+300), 1h +486% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +486% (need +50..+300), 1h +486% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $23,022 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/27=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.819%, max drawdown -1.039%, 30m change 4.819%, first touch neither, hypothetical exit F6_TIME 2.744% → WIN
