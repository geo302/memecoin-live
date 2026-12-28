---
near_miss: "NM-0563"
symbol: "GMBL"
contract: "0x5707aB4855EdE2CD41D10634329226B9734a278B"
detected_at: "2026-12-13T01:37:15-05:00"
failed_check: "F1"
failed_detail: "5m +488% (need +50..+300), 1h +488% (need <= +3500)"
margin_diff: 188.0
margin_diff_pct: 62.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.991
max_drawdown_pct: 0.0
chg_30m_pct: 7.991
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.852
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0563 GMBL

Coin: [[GMBL-5707278b]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +488% (need +50..+300), 1h +488% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +488% (need +50..+300), 1h +488% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $23,503 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 63/31=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.991%, max drawdown 0.0%, 30m change 7.991%, first touch neither, hypothetical exit F6_TIME 5.852% → WIN
