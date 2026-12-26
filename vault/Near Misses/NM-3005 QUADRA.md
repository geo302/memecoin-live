---
near_miss: "NM-3005"
symbol: "QUADRA"
contract: "0x3b6bb843A2c35f8D72d7DC4F76Fe3DeF4D1f00D0"
detected_at: "2026-12-21T02:01:23-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 2.952e-05->2.822e-05 (-4.4%, need -5%..+10%), liq $22,510->$21,697 (-3.6%, need >=-5%), 5m +271% (need +50..+300), buys/sells 50/27=1.85 (need >=2) | failed: buys/sells now 50/27=1.85 < 2"
margin_diff: 0.6
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.247
max_drawdown_pct: -7.825
chg_30m_pct: -7.825
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -9.65
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "loss"]
---
# Near miss NM-3005 QUADRA

Coin: [[QUADRA-3b6b00d0]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 2.952e-05->2.822e-05 (-4.4%, need -5%..+10%), liq $22,510->$21,697 (-3.6%, need >=-5%), 5m +271% (need +50..+300), buys/sells 50/27=1.85 (need >=2) | failed: buys/sells now 50/27=1.85 < 2

## All checks
- [[Rule F1]] PASS: 5m +288% (need +50..+300), 1h +288% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $22,510 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 43/21=2.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 2.952e-05->2.822e-05 (-4.4%, need -5%..+10%), liq $22,510->$21,697 (-3.6%, need >=-5%), 5m +271% (need +50..+300), buys/sells 50/27=1.85 (need >=2) | failed: buys/sells now 50/27=1.85 < 2

## 30-minute tracking
status done, max gain 11.247%, max drawdown -7.825%, 30m change -7.825%, first touch neither, hypothetical exit BREAKEVEN -9.65% → LOSS
