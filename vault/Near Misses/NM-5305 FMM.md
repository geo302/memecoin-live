---
near_miss: "NM-5305"
symbol: "FMM"
contract: "0xeaaDE36Cde8eB61035BB730a5c6920643Af7eD5b"
detected_at: "2026-12-26T21:25:35-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.654e-05->8.603e-05 (+29.3%, need -5%..+10%), liq $20,518->$23,305 (+13.6%, need >=-5%), 5m +417% (need +50..+300), buys/sells 98/51=1.92 (need >=2) | failed: price +29.3% > +10% spike cap vs scout, 5m now +417% outside +50..+300, buys/sells now 98/51=1.92 < 2"
margin_diff: 34.29
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 59.152
max_drawdown_pct: 0.0
chg_30m_pct: 59.152
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.487
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5305 FMM

Coin: [[FMM-eaaded5b]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.654e-05->8.603e-05 (+29.3%, need -5%..+10%), liq $20,518->$23,305 (+13.6%, need >=-5%), 5m +417% (need +50..+300), buys/sells 98/51=1.92 (need >=2) | failed: price +29.3% > +10% spike cap vs scout, 5m now +417% outside +50..+300, buys/sells now 98/51=1.92 < 2

## All checks
- [[Rule F1]] PASS: 5m +300% (need +50..+300), 1h +300% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $20,518 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 74/32=2.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.654e-05->8.603e-05 (+29.3%, need -5%..+10%), liq $20,518->$23,305 (+13.6%, need >=-5%), 5m +417% (need +50..+300), buys/sells 98/51=1.92 (need >=2) | failed: price +29.3% > +10% spike cap vs scout, 5m now +417% outside +50..+300, buys/sells now 98/51=1.92 < 2

## 30-minute tracking
status done, max gain 59.152%, max drawdown 0.0%, 30m change 59.152%, first touch TP, hypothetical exit TP 30.487% → WIN
