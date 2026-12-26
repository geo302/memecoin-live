---
near_miss: "NM-4754"
symbol: "TAPP"
contract: "0xbe87BC228e4c4E2C27C5Df4e6303710992cD5f6D"
detected_at: "2026-12-25T15:07:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/60=1.35 (need >=2)"
margin_diff: -0.65
margin_diff_pct: -32.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.715
max_drawdown_pct: 0.0
chg_30m_pct: 6.715
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.602
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4754 TAPP

Coin: [[TAPP-be875f6d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/60=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +250% (need +50..+300), 1h +250% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $44,322 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/60=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 6.715%, max drawdown 0.0%, 30m change 6.715%, first touch neither, hypothetical exit F6_TIME 4.602% → WIN
