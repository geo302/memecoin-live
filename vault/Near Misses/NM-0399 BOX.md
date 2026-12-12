---
near_miss: "NM-0399"
symbol: "BOX"
contract: "0xC0CA0Ad45C3bE903541dfb25CE6a8cC14Aae962A"
detected_at: "2026-12-10T18:25:25-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 2.937e-05->2.943e-05 (+0.2%, need -5%..+10%), liq $21,966->$21,989 (+0.1%, need >=-5%), 5m +38.62% (need +50..+300), buys/sells 83/38=2.18 (need >=2) | failed: 5m now +38.62% outside +50..+300"
margin_diff: 5.2
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.694
max_drawdown_pct: -75.216
chg_30m_pct: -75.216
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.147
hypothetical_outcome: "WIN"
smart_wallet_count: 17
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-0399 BOX

Coin: [[BOX-c0ca962a]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 2.937e-05->2.943e-05 (+0.2%, need -5%..+10%), liq $21,966->$21,989 (+0.1%, need >=-5%), 5m +38.62% (need +50..+300), buys/sells 83/38=2.18 (need >=2) | failed: 5m now +38.62% outside +50..+300

## All checks
- [[Rule F1]] PASS: 5m +70.89% (need +50..+300), 1h +305% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $21,966 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 81/38=2.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 2.937e-05->2.943e-05 (+0.2%, need -5%..+10%), liq $21,966->$21,989 (+0.1%, need >=-5%), 5m +38.62% (need +50..+300), buys/sells 83/38=2.18 (need >=2) | failed: 5m now +38.62% outside +50..+300

## 30-minute tracking
status done, max gain 53.694%, max drawdown -75.216%, 30m change -75.216%, first touch TP, hypothetical exit TP 20.147% → WIN
