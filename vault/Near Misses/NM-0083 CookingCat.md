---
near_miss: "NM-0083"
symbol: "CookingCat"
contract: "0xb902E88074aF046cF38e95faFd3663Df5297029c"
detected_at: "2026-12-01T09:25:36-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 5.481e-05->5.561e-05 (+1.5%, need -5%..+10%), liq $30,174->$30,437 (+0.9%, need >=-5%), 5m +345% (need +50..+150), buys/sells 70/29=2.41 (need >=2) | failed: 5m now +345% outside +50..+150"
margin_diff: 6.46
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 204.689
max_drawdown_pct: 0.0
chg_30m_pct: 196.661
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.124
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-0083 CookingCat

Coin: [[CookingCat-b902029c]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 5.481e-05->5.561e-05 (+1.5%, need -5%..+10%), liq $30,174->$30,437 (+0.9%, need >=-5%), 5m +345% (need +50..+150), buys/sells 70/29=2.41 (need >=2) | failed: 5m now +345% outside +50..+150

## All checks
- [[Rule F1]] PASS: 5m +88.36% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.62 (need >=0.82)
- [[Rule F3]] PASS: liq $30,174 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 68/29=2.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 5.481e-05->5.561e-05 (+1.5%, need -5%..+10%), liq $30,174->$30,437 (+0.9%, need >=-5%), 5m +345% (need +50..+150), buys/sells 70/29=2.41 (need >=2) | failed: 5m now +345% outside +50..+150

## 30-minute tracking
status done, max gain 204.689%, max drawdown 0.0%, 30m change 196.661%, first touch TP, hypothetical exit TP 32.124% → WIN
