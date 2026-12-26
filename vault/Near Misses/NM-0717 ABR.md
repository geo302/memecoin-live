---
near_miss: "NM-0717"
symbol: "ABR"
contract: "0xCf6e3272Ab3D0B6cff9871FC17146Ec0372b2298"
detected_at: "2026-12-14T13:02:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 506/318=1.59 (need >=2)"
margin_diff: -0.409
margin_diff_pct: -20.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.078
max_drawdown_pct: -16.119
chg_30m_pct: 37.332
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.014
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0717 ABR

Coin: [[ABR-cf6e2298]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 506/318=1.59 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +63.6% (need +50..+300), 1h +3215% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.01 (need >=0.82)
- [[Rule F3]] PASS: liq $69,005 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 506/318=1.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 48.078%, max drawdown -16.119%, 30m change 37.332%, first touch SL, hypothetical exit STOP -12.014% → LOSS
