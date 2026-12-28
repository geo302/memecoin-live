---
near_miss: "NM-2973"
symbol: "SOLC"
contract: "0x2c15fc9CA8eE96407D416b8EB1684716140905Ee"
detected_at: "2026-12-20T23:33:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/65=1.18 (need >=2)"
margin_diff: -0.815
margin_diff_pct: -40.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.083
max_drawdown_pct: -3.404
chg_30m_pct: -3.404
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.317
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2973 SOLC

Coin: [[SOLC-2c1505ee]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/65=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $37,564 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/65=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.083%, max drawdown -3.404%, 30m change -3.404%, first touch neither, hypothetical exit F6_TIME -5.317% → LOSS
