---
near_miss: "NM-3991"
symbol: "CookingCat"
contract: "0x4c3134e9240B72b7BDb9c9AfC4d84cE03809D005"
detected_at: "2026-12-23T17:31:05-05:00"
failed_check: "F8"
failed_detail: "[pause-restarted x1: on-chain 4.61965e-05->5.14603e-05] F8 FAIL recheck 96s [fresh dexscreener pairs, cf MISS, try 1]: price 3.176e-05->4.632e-05 (+11.4%, need -5%..+10%), liq $24,958->$32,054 (+7.8%, need >=-5%), 5m +405% (need +50..+300), buys/sells 73/37=1.97 (need >=2) | failed: price +11.4% > +10% spike cap vs scout, 5m now +405% outside +50..+300, buys/sells now 73/37=1.97 < 2"
margin_diff: 16.39
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 200.504
max_drawdown_pct: 0.0
chg_30m_pct: 162.059
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 66.813
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-3991 CookingCat

Coin: [[CookingCat-4c31d005]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: [pause-restarted x1: on-chain 4.61965e-05->5.14603e-05] F8 FAIL recheck 96s [fresh dexscreener pairs, cf MISS, try 1]: price 3.176e-05->4.632e-05 (+11.4%, need -5%..+10%), liq $24,958->$32,054 (+7.8%, need >=-5%), 5m +405% (need +50..+300), buys/sells 73/37=1.97 (need >=2) | failed: price +11.4% > +10% spike cap vs scout, 5m now +405% outside +50..+300, buys/sells now 73/37=1.97 < 2

## All checks
- [[Rule F1]] PASS: 5m +247% (need +50..+300), 1h +247% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $24,958 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 40/20=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: [pause-restarted x1: on-chain 4.61965e-05->5.14603e-05] F8 FAIL recheck 96s [fresh dexscreener pairs, cf MISS, try 1]: price 3.176e-05->4.632e-05 (+11.4%, need -5%..+10%), liq $24,958->$32,054 (+7.8%, need >=-5%), 5m +405% (need +50..+300), buys/sells 73/37=1.97 (need >=2) | failed: price +11.4% > +10% spike cap vs scout, 5m now +405% outside +50..+300, buys/sells now 73/37=1.97 < 2

## 30-minute tracking
status done, max gain 200.504%, max drawdown 0.0%, 30m change 162.059%, first touch TP, hypothetical exit TP 66.813% → WIN
