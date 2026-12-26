---
near_miss: "NM-1759"
symbol: "CLANK"
contract: "0xaCB5EdB5e1C0d194629B1d6326a5F50249755A9a"
detected_at: "2026-12-18T09:21:41-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.255e-05->4.032e-05 (-5.2%, need -5%..+10%), liq $25,504->$24,673 (-3.3%, need >=-5%), 5m +57.43% (need +50..+300), buys/sells 70/28=2.50 (need >=2) | failed: price -5.2% < -5% vs scout"
margin_diff: -0.24
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 139.953
max_drawdown_pct: -6.439
chg_30m_pct: 118.707
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.638
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-1759 CLANK

Coin: [[CLANK-acb55a9a]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.255e-05->4.032e-05 (-5.2%, need -5%..+10%), liq $25,504->$24,673 (-3.3%, need >=-5%), 5m +57.43% (need +50..+300), buys/sells 70/28=2.50 (need >=2) | failed: price -5.2% < -5% vs scout

## All checks
- [[Rule F1]] PASS: 5m +66.15% (need +50..+300), 1h +645% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $25,504 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/25=2.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 4.255e-05->4.032e-05 (-5.2%, need -5%..+10%), liq $25,504->$24,673 (-3.3%, need >=-5%), 5m +57.43% (need +50..+300), buys/sells 70/28=2.50 (need >=2) | failed: price -5.2% < -5% vs scout

## 30-minute tracking
status done, max gain 139.953%, max drawdown -6.439%, 30m change 118.707%, first touch TP, hypothetical exit TP 35.638% → WIN
