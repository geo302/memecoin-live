---
near_miss: "NM-3876"
symbol: "CookingCat"
contract: "0xb200000000000000000000b658952b190EF66400"
detected_at: "2026-12-23T10:06:08-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.44 (need >=0.82)"
margin_diff: -0.38
margin_diff_pct: -46.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 134.635
max_drawdown_pct: -67.364
chg_30m_pct: -67.364
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -25.398
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3876 CookingCat

Coin: [[CookingCat-b2006400]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.44 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.44 (need >=0.82)
- [[Rule F3]] PASS: liq $26,175 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 34/12=2.83 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 134.635%, max drawdown -67.364%, 30m change -67.364%, first touch SL, hypothetical exit STOP -25.398% → LOSS
