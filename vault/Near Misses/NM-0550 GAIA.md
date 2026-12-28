---
near_miss: "NM-0550"
symbol: "GAIA"
contract: "0xeD4219416d867EA1FfA26B0E1231FC8CbADEd746"
detected_at: "2026-12-12T23:15:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/43=1.88 (need >=2)"
margin_diff: -0.116
margin_diff_pct: -5.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.961
chg_30m_pct: -1.961
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.902
hypothetical_outcome: "LOSS"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0550 GAIA

Coin: [[GAIA-ed42d746]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/43=1.88 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +590% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.54 (need >=0.82)
- [[Rule F3]] PASS: liq $25,117 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/43=1.88 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.961%, 30m change -1.961%, first touch neither, hypothetical exit F6_TIME -3.902% → LOSS
