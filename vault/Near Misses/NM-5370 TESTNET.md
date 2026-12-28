---
near_miss: "NM-5370"
symbol: "TESTNET"
contract: "0x0851058f622d548D8A1C293AE468Af08Cf7d3A5e"
detected_at: "2026-12-27T01:23:14-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.664e-05->7.684e-05 (+15.3%, need -5%..+10%), liq $20,528->$22,037 (+7.4%, need >=-5%), 5m +362% (need +50..+300), buys/sells 88/38=2.32 (need >=2) | failed: price +15.3% > +10% spike cap vs scout, 5m now +362% outside +50..+300"
margin_diff: 20.31
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 62.965
max_drawdown_pct: 0.0
chg_30m_pct: 20.633
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 59.738
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5370 TESTNET

Coin: [[TESTNET-08513a5e]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.664e-05->7.684e-05 (+15.3%, need -5%..+10%), liq $20,528->$22,037 (+7.4%, need >=-5%), 5m +362% (need +50..+300), buys/sells 88/38=2.32 (need >=2) | failed: price +15.3% > +10% spike cap vs scout, 5m now +362% outside +50..+300

## All checks
- [[Rule F1]] PASS: 5m +300% (need +50..+300), 1h +300% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $20,528 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/23=2.57 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.664e-05->7.684e-05 (+15.3%, need -5%..+10%), liq $20,528->$22,037 (+7.4%, need >=-5%), 5m +362% (need +50..+300), buys/sells 88/38=2.32 (need >=2) | failed: price +15.3% > +10% spike cap vs scout, 5m now +362% outside +50..+300

## 30-minute tracking
status done, max gain 62.965%, max drawdown 0.0%, 30m change 20.633%, first touch TP, hypothetical exit TP 59.738% → WIN
