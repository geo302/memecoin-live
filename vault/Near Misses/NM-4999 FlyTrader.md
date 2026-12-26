---
near_miss: "NM-4999"
symbol: "FlyTrader"
contract: "0xfCa9AdB9FbA725db4d009f373D3Eb7f2bDde668A"
detected_at: "2026-12-26T04:29:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/65=1.28 (need >=2)"
margin_diff: -0.723
margin_diff_pct: -36.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.607
max_drawdown_pct: -14.514
chg_30m_pct: 13.607
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.207
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4999 FlyTrader

Coin: [[FlyTrader-fca9668a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/65=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +218% (need +50..+300), 1h +218% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $42,039 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/65=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 13.607%, max drawdown -14.514%, 30m change 13.607%, first touch SL, hypothetical exit STOP -16.207% → LOSS
