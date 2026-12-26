---
near_miss: "NM-1078"
symbol: "BLOCKFLY"
contract: "0x2cf7BbA35d70dba5de4634364970C16e93B4fB6c"
detected_at: "2026-12-16T10:14:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/93=0.98 (need >=2)"
margin_diff: -1.022
margin_diff_pct: -51.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.154
max_drawdown_pct: 0.0
chg_30m_pct: 4.154
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.091
hypothetical_outcome: "WIN"
smart_wallet_count: 36
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1078 BLOCKFLY

Coin: [[BLOCKFLY-2cf7fb6c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/93=0.98 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $32,254 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/93=0.98 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.154%, max drawdown 0.0%, 30m change 4.154%, first touch neither, hypothetical exit F6_TIME 2.091% → WIN
