---
near_miss: "NM-2370"
symbol: "INSTAR"
contract: "0xD07D8C88e7A0bE955A547Bb5555FdCD57f3F825d"
detected_at: "2026-12-19T15:35:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 120/83=1.45 (need >=2)"
margin_diff: -0.554
margin_diff_pct: -27.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -14.394
chg_30m_pct: -14.394
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.089
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2370 INSTAR

Coin: [[INSTAR-d07d825d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 120/83=1.45 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +263% (need +50..+300), 1h +1036% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.60 (need >=0.82)
- [[Rule F3]] PASS: liq $33,896 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 120/83=1.45 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -14.394%, 30m change -14.394%, first touch SL, hypothetical exit STOP -16.089% → LOSS
