---
near_miss: "NM-5004"
symbol: "FlyTrader"
contract: "0x0394d2a3093c75cbf272bA24CA9e0232c0e02C05"
detected_at: "2026-12-26T04:39:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/56=1.39 (need >=2)"
margin_diff: -0.607
margin_diff_pct: -30.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.721
chg_30m_pct: -7.391
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.489
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5004 FlyTrader

Coin: [[FlyTrader-03942c05]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/56=1.39 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +272% (need +50..+300), 1h +272% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $45,472 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/56=1.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.721%, 30m change -7.391%, first touch SL, hypothetical exit STOP -12.489% → LOSS
