---
near_miss: "NM-4919"
symbol: "FMM"
contract: "0x97Cbe17D8386c27160bCb37dfc4bEB941E50f576"
detected_at: "2026-12-25T23:47:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 55/49=1.12 (need >=2)"
margin_diff: -0.878
margin_diff_pct: -43.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.247
max_drawdown_pct: 0.0
chg_30m_pct: 1.247
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.758
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4919 FMM

Coin: [[FMM-97cbf576]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 55/49=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +119% (need +50..+300), 1h +119% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $34,675 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 55/49=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.247%, max drawdown 0.0%, 30m change 1.247%, first touch neither, hypothetical exit F6_TIME -0.758% → LOSS
