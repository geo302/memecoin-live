---
near_miss: "NM-3909"
symbol: "CookingCat"
contract: "0xb200000000000000000000c02Ac4EfaaC3c5170C"
detected_at: "2026-12-23T12:19:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 452/354=1.28 (need >=2)"
margin_diff: -0.723
margin_diff_pct: -36.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.35
max_drawdown_pct: -48.861
chg_30m_pct: 29.515
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -42.406
hypothetical_outcome: "LOSS"
smart_wallet_count: 47
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3909 CookingCat

Coin: [[CookingCat-b200170c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 452/354=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +55.61% (need +50..+300), 1h +105% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.79 (need >=0.82)
- [[Rule F3]] PASS: liq $78,788 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 452/354=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 48.35%, max drawdown -48.861%, 30m change 29.515%, first touch SL, hypothetical exit STOP -42.406% → LOSS
