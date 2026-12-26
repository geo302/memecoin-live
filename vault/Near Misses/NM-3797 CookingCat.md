---
near_miss: "NM-3797"
symbol: "CookingCat"
contract: "0xb2000000000000000000007FCd47d5121f0Bf7da"
detected_at: "2026-12-23T04:54:12-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.56 (need >=0.82)"
margin_diff: -0.258
margin_diff_pct: -31.46
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 239.628
max_drawdown_pct: -16.78
chg_30m_pct: 151.455
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.428
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3797 CookingCat

Coin: [[CookingCat-b200f7da]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.56 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +112% (need +50..+300), 1h +112% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.56 (need >=0.82)
- [[Rule F3]] PASS: liq $29,120 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 41/17=2.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 239.628%, max drawdown -16.78%, 30m change 151.455%, first touch SL, hypothetical exit STOP -18.428% → LOSS
