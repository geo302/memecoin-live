---
near_miss: "NM-1772"
symbol: "RTM"
contract: "0x779ac621bEEF17F038e596a2e76E0e5869a101BB"
detected_at: "2026-12-18T10:00:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/86=1.12 (need >=2)"
margin_diff: -0.884
margin_diff_pct: -44.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.408
chg_30m_pct: -1.374
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.327
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1772 RTM

Coin: [[RTM-779a01bb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/86=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $39,983 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/86=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.408%, 30m change -1.374%, first touch neither, hypothetical exit F6_TIME -3.327% → LOSS
