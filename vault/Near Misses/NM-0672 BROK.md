---
near_miss: "NM-0672"
symbol: "BROK"
contract: "0x3B56CbE9B2483DF9DBe080E052F5f1A9aF31f415"
detected_at: "2026-12-13T23:54:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/51=1.71 (need >=2)"
margin_diff: -0.294
margin_diff_pct: -14.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.316
max_drawdown_pct: -2.193
chg_30m_pct: 1.316
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.69
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0672 BROK

Coin: [[BROK-3b56f415]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/51=1.71 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +636% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.56 (need >=0.82)
- [[Rule F3]] PASS: liq $25,958 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/51=1.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.97 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.316%, max drawdown -2.193%, 30m change 1.316%, first touch neither, hypothetical exit F6_TIME -0.69% → LOSS
