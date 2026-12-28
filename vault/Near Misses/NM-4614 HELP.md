---
near_miss: "NM-4614"
symbol: "HELP"
contract: "0x3b0d0Ce2423f3561C9422DA78121A06030FCFc8F"
detected_at: "2026-12-25T05:20:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/59=1.34 (need >=2)"
margin_diff: -0.661
margin_diff_pct: -33.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.72
max_drawdown_pct: 0.0
chg_30m_pct: 6.72
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.607
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4614 HELP

Coin: [[HELP-3b0dfc8f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/59=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +254% (need +50..+300), 1h +254% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $45,251 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/59=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.72%, max drawdown 0.0%, 30m change 6.72%, first touch neither, hypothetical exit F6_TIME 4.607% → WIN
