---
near_miss: "NM-5210"
symbol: "BEEBRAIN"
contract: "0x8EEe25f132515AD2028bAc914c5e058790fCF06E"
detected_at: "2026-12-26T15:52:23-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.409e-05->7.022e-05 (+9.6%, need -5%..+10%), liq $20,135->$21,072 (+4.7%, need >=-5%), 5m +321% (need +50..+300), buys/sells 108/52=2.08 (need >=2) | failed: 5m now +321% outside +50..+300"
margin_diff: 14.56
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.724
max_drawdown_pct: 0.0
chg_30m_pct: 3.651
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 1.599
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5210 BEEBRAIN

Coin: [[BEEBRAIN-8eeef06e]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.409e-05->7.022e-05 (+9.6%, need -5%..+10%), liq $20,135->$21,072 (+4.7%, need >=-5%), 5m +321% (need +50..+300), buys/sells 108/52=2.08 (need >=2) | failed: 5m now +321% outside +50..+300

## All checks
- [[Rule F1]] PASS: 5m +284% (need +50..+300), 1h +284% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] PASS: liq $20,135 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 86/40=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.409e-05->7.022e-05 (+9.6%, need -5%..+10%), liq $20,135->$21,072 (+4.7%, need >=-5%), 5m +321% (need +50..+300), buys/sells 108/52=2.08 (need >=2) | failed: 5m now +321% outside +50..+300

## 30-minute tracking
status done, max gain 18.724%, max drawdown 0.0%, 30m change 3.651%, first touch neither, hypothetical exit TIME_30M 1.599% → WIN
