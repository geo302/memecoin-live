---
near_miss: "NM-3142"
symbol: "PolarBears"
contract: "0x751367b01f930D4b2B0c0Da84c9Bc87fee1ea474"
detected_at: "2026-12-21T12:05:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 157/140=1.12 (need >=2)"
margin_diff: -0.879
margin_diff_pct: -43.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.038
max_drawdown_pct: 0.0
chg_30m_pct: 40.038
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.265
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3142 PolarBears

Coin: [[PolarBears-7513a474]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 157/140=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $37,746 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 157/140=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.038%, max drawdown 0.0%, 30m change 40.038%, first touch TP, hypothetical exit TP 37.265% → WIN
