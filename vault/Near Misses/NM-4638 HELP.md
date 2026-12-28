---
near_miss: "NM-4638"
symbol: "HELP"
contract: "0x44e8bd684C787F74Ec8Be6E30DBcd6fadbf21f95"
detected_at: "2026-12-25T07:06:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 108/89=1.21 (need >=2)"
margin_diff: -0.787
margin_diff_pct: -39.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4638 HELP

Coin: [[HELP-44e81f95]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 108/89=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +506% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.14 (need >=0.82)
- [[Rule F3]] PASS: liq $25,741 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 108/89=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.57 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
