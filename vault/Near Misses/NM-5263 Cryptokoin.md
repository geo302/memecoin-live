---
near_miss: "NM-5263"
symbol: "Cryptokoin"
contract: "0x88dDF0bC00A968e379B56d24a73C36505bFCb108"
detected_at: "2026-12-26T19:09:58-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001684->0.0002083 (+23.7%, need -5%..+10%), liq $40,014->$44,488 (+11.2%, need >=-5%), 5m +251% (need +50..+300), buys/sells 119/60=1.98 (need >=2) | failed: price +23.7% > +10% spike cap vs scout, buys/sells now 119/60=1.98 < 2"
margin_diff: 28.69
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.694
max_drawdown_pct: 0.0
chg_30m_pct: 23.694
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.244
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5263 Cryptokoin

Coin: [[Cryptokoin-88ddb108]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001684->0.0002083 (+23.7%, need -5%..+10%), liq $40,014->$44,488 (+11.2%, need >=-5%), 5m +251% (need +50..+300), buys/sells 119/60=1.98 (need >=2) | failed: price +23.7% > +10% spike cap vs scout, buys/sells now 119/60=1.98 < 2

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $40,014 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 95/45=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001684->0.0002083 (+23.7%, need -5%..+10%), liq $40,014->$44,488 (+11.2%, need >=-5%), 5m +251% (need +50..+300), buys/sells 119/60=1.98 (need >=2) | failed: price +23.7% > +10% spike cap vs scout, buys/sells now 119/60=1.98 < 2

## 30-minute tracking
status done, max gain 23.694%, max drawdown 0.0%, 30m change 23.694%, first touch TP, hypothetical exit TP 21.244% → WIN
