---
near_miss: "NM-3510"
symbol: "Grinch"
contract: "0x2a00691a9BDdE496A0f8B83C7c71917d6ce49068"
detected_at: "2026-12-22T10:26:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/59=1.24 (need >=2)"
margin_diff: -0.763
margin_diff_pct: -38.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.213
max_drawdown_pct: 0.0
chg_30m_pct: 0.601
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.391
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3510 Grinch

Coin: [[Grinch-2a009068]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/59=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $40,180 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/59=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.213%, max drawdown 0.0%, 30m change 0.601%, first touch neither, hypothetical exit F6_TIME -1.391% → LOSS
