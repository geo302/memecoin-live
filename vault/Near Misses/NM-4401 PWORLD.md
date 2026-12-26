---
near_miss: "NM-4401"
symbol: "PWORLD"
contract: "0xdd162b4E745129F2B2B6cF07967d032971320983"
detected_at: "2026-12-24T17:00:15-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 2.691e-05->3.234e-05 (+20.2%, need -5%..+10%), liq $21,133->$23,910 (+13.1%, need >=-5%), 5m +317% (need +50..+300), buys/sells 51/29=1.76 (need >=2) | failed: price +20.2% > +10% spike cap vs scout, 5m now +317% outside +50..+300, buys/sells now 51/29=1.76 < 2"
margin_diff: 25.18
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 122.371
max_drawdown_pct: 0.0
chg_30m_pct: 103.047
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.842
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-4401 PWORLD

Coin: [[PWORLD-dd160983]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 2.691e-05->3.234e-05 (+20.2%, need -5%..+10%), liq $21,133->$23,910 (+13.1%, need >=-5%), 5m +317% (need +50..+300), buys/sells 51/29=1.76 (need >=2) | failed: price +20.2% > +10% spike cap vs scout, 5m now +317% outside +50..+300, buys/sells now 51/29=1.76 < 2

## All checks
- [[Rule F1]] PASS: 5m +247% (need +50..+300), 1h +247% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $21,133 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 37/18=2.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 2.691e-05->3.234e-05 (+20.2%, need -5%..+10%), liq $21,133->$23,910 (+13.1%, need >=-5%), 5m +317% (need +50..+300), buys/sells 51/29=1.76 (need >=2) | failed: price +20.2% > +10% spike cap vs scout, 5m now +317% outside +50..+300, buys/sells now 51/29=1.76 < 2

## 30-minute tracking
status done, max gain 122.371%, max drawdown 0.0%, 30m change 103.047%, first touch TP, hypothetical exit TP 32.842% → WIN
