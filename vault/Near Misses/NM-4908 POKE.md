---
near_miss: "NM-4908"
symbol: "POKE"
contract: "0xF4a8E9c1A8DCDEEe06B54d12eb87542e9160dB07"
detected_at: "2026-12-25T23:22:52-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 4.233e-07->6.744e-07 (+59.3%, need -5%..+10%), liq $35,256->$43,319 (+22.9%, need >=-5%), 5m +381% (need +50..+300), buys/sells 165/53=3.11 (need >=2) | failed: price +59.3% > +10% spike cap vs scout, 5m now +381% outside +50..+300"
margin_diff: 64.32
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 166.714
max_drawdown_pct: 0.0
chg_30m_pct: 114.316
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.974
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-4908 POKE

Coin: [[POKE-f4a8db07]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 4.233e-07->6.744e-07 (+59.3%, need -5%..+10%), liq $35,256->$43,319 (+22.9%, need >=-5%), 5m +381% (need +50..+300), buys/sells 165/53=3.11 (need >=2) | failed: price +59.3% > +10% spike cap vs scout, 5m now +381% outside +50..+300

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +284% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.36 (need >=0.82)
- [[Rule F3]] PASS: liq $35,256 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 144/49=2.94 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 4.233e-07->6.744e-07 (+59.3%, need -5%..+10%), liq $35,256->$43,319 (+22.9%, need >=-5%), 5m +381% (need +50..+300), buys/sells 165/53=3.11 (need >=2) | failed: price +59.3% > +10% spike cap vs scout, 5m now +381% outside +50..+300

## 30-minute tracking
status done, max gain 166.714%, max drawdown 0.0%, 30m change 114.316%, first touch TP, hypothetical exit TP 40.974% → WIN
