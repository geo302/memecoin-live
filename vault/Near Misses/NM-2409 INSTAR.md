---
near_miss: "NM-2409"
symbol: "INSTAR"
contract: "0xde1fECadF789F66C073382E372f31b9Fb166701d"
detected_at: "2026-12-19T17:43:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 105/96=1.09 (need >=2)"
margin_diff: -0.906
margin_diff_pct: -45.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.998
chg_30m_pct: -5.998
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.86
hypothetical_outcome: "LOSS"
smart_wallet_count: 31
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2409 INSTAR

Coin: [[INSTAR-de1f701d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 105/96=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +281% (need +50..+300), 1h +281% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $45,787 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 105/96=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.998%, 30m change -5.998%, first touch neither, hypothetical exit F6_TIME -7.86% → LOSS
