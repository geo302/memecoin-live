---
near_miss: "NM-0592"
symbol: "BLINDDATE"
contract: "0x8eCb86D497a0CAB7865080B1076e4B6C5eFAFF22"
detected_at: "2026-12-13T06:27:01-05:00"
failed_check: "F1"
failed_detail: "5m +451% (need +50..+300), 1h +451% (need <= +3500)"
margin_diff: 151.0
margin_diff_pct: 50.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.301
max_drawdown_pct: 0.0
chg_30m_pct: 11.301
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.097
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0592 BLINDDATE

Coin: [[BLINDDATE-8ecbff22]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +451% (need +50..+300), 1h +451% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +451% (need +50..+300), 1h +451% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $22,550 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 52/26=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.301%, max drawdown 0.0%, 30m change 11.301%, first touch neither, hypothetical exit TIME_30M 9.097% → WIN
