---
near_miss: "NM-0428"
symbol: "CALYPSO"
contract: "0x8540F539512C6652f9962cb0773E2C13950CdbfE"
detected_at: "2026-12-11T15:36:58-05:00"
failed_check: "F1"
failed_detail: "5m +696% (need +50..+300), 1h +696% (need <= +3500)"
margin_diff: 396.0
margin_diff_pct: 132.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.33
max_drawdown_pct: -0.218
chg_30m_pct: 43.33
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -2.194
hypothetical_outcome: "LOSS"
smart_wallet_count: 34
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0428 CALYPSO

Coin: [[CALYPSO-8540dbfe]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +696% (need +50..+300), 1h +696% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +696% (need +50..+300), 1h +696% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $26,820 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 75/34=2.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 43.33%, max drawdown -0.218%, 30m change 43.33%, first touch TP, hypothetical exit BREAKEVEN -2.194% → LOSS
