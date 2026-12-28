---
near_miss: "NM-5297"
symbol: "Canju"
contract: "0xFFF98D96C144ACC1CF1c08bdCbD31e06893e4C52"
detected_at: "2026-12-26T21:09:06-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.586e-05->5.856e-05 (-11.1%, need -5%..+10%), liq $20,424->$19,258 (-5.7%, need >=-5%), 5m +251% (need +50..+300), buys/sells 78/37=2.11 (need >=2) | failed: price -11.1% < -5% vs scout, liq -5.7% < -5% vs scout"
margin_diff: -6.08
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.036
max_drawdown_pct: 0.0
chg_30m_pct: 31.036
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.827
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5297 Canju

Coin: [[Canju-fff94c52]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.586e-05->5.856e-05 (-11.1%, need -5%..+10%), liq $20,424->$19,258 (-5.7%, need >=-5%), 5m +251% (need +50..+300), buys/sells 78/37=2.11 (need >=2) | failed: price -11.1% < -5% vs scout, liq -5.7% < -5% vs scout

## All checks
- [[Rule F1]] PASS: 5m +294% (need +50..+300), 1h +294% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $20,424 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 64/30=2.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.586e-05->5.856e-05 (-11.1%, need -5%..+10%), liq $20,424->$19,258 (-5.7%, need >=-5%), 5m +251% (need +50..+300), buys/sells 78/37=2.11 (need >=2) | failed: price -11.1% < -5% vs scout, liq -5.7% < -5% vs scout

## 30-minute tracking
status done, max gain 31.036%, max drawdown 0.0%, 30m change 31.036%, first touch TP, hypothetical exit TP 23.827% → WIN
