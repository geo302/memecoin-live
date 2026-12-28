---
near_miss: "NM-2500"
symbol: "INSTAR"
contract: "0xc12E9BECf22A9462e4955871e8a44aC201E357BA"
detected_at: "2026-12-19T22:14:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 130/100=1.30 (need >=2)"
margin_diff: -0.7
margin_diff_pct: -35.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.887
chg_30m_pct: -1.887
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.83
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2500 INSTAR

Coin: [[INSTAR-c12e57ba]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 130/100=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +122% (need +50..+300), 1h +844% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.94 (need >=0.82)
- [[Rule F3]] PASS: liq $30,943 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 130/100=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.887%, 30m change -1.887%, first touch neither, hypothetical exit F6_TIME -3.83% → LOSS
