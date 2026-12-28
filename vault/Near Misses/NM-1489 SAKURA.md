---
near_miss: "NM-1489"
symbol: "SAKURA"
contract: "0x69e00f8a380894E4e7a15ae3DEceCa5ff491b1A0"
detected_at: "2026-12-17T14:48:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/49=1.80 (need >=2)"
margin_diff: -0.204
margin_diff_pct: -10.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1489 SAKURA

Coin: [[SAKURA-69e0b1a0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/49=1.80 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +582% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.30 (need >=0.82)
- [[Rule F3]] PASS: liq $25,295 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/49=1.80 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
