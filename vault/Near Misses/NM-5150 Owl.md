---
near_miss: "NM-5150"
symbol: "Owl"
contract: "0xCB37258F617A202a5a84e288e7CA661f964Ad869"
detected_at: "2026-12-26T13:25:56-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.357e-05->7.185e-05 (+13.0%, need -5%..+10%), liq $20,097->$21,354 (+6.3%, need >=-5%), 5m +330% (need +50..+300), buys/sells 83/35=2.37 (need >=2) | failed: price +13.0% > +10% spike cap vs scout, 5m now +330% outside +50..+300"
margin_diff: 18.03
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.444
max_drawdown_pct: 0.0
chg_30m_pct: 40.444
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.663
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5150 Owl

Coin: [[Owl-cb37d869]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.357e-05->7.185e-05 (+13.0%, need -5%..+10%), liq $20,097->$21,354 (+6.3%, need >=-5%), 5m +330% (need +50..+300), buys/sells 83/35=2.37 (need >=2) | failed: price +13.0% > +10% spike cap vs scout, 5m now +330% outside +50..+300

## All checks
- [[Rule F1]] PASS: 5m +280% (need +50..+300), 1h +280% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $20,097 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 61/22=2.77 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.357e-05->7.185e-05 (+13.0%, need -5%..+10%), liq $20,097->$21,354 (+6.3%, need >=-5%), 5m +330% (need +50..+300), buys/sells 83/35=2.37 (need >=2) | failed: price +13.0% > +10% spike cap vs scout, 5m now +330% outside +50..+300

## 30-minute tracking
status done, max gain 40.444%, max drawdown 0.0%, 30m change 40.444%, first touch TP, hypothetical exit TP 37.663% → WIN
