---
near_miss: "NM-5320"
symbol: "ROLLY"
contract: "0xa4eCA80CC06baaBb4F14b94De4CcBB17f1D1e40A"
detected_at: "2026-12-26T22:24:49-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 32s [fresh dexscreener pairs, cf MISS, try 2]: price 6.356e-05->7.776e-05 (+22.3%, need -5%..+10%), liq $20,032->$22,157 (+10.6%, need >=-5%), 5m +367% (need +50..+300), buys/sells 122/63=1.94 (need >=2) | failed: price +22.3% > +10% spike cap vs scout, 5m now +367% outside +50..+300, buys/sells now 122/63=1.94 < 2"
margin_diff: 27.34
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.516
max_drawdown_pct: 0.0
chg_30m_pct: 33.543
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.869
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5320 ROLLY

Coin: [[ROLLY-a4ece40a]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 32s [fresh dexscreener pairs, cf MISS, try 2]: price 6.356e-05->7.776e-05 (+22.3%, need -5%..+10%), liq $20,032->$22,157 (+10.6%, need >=-5%), 5m +367% (need +50..+300), buys/sells 122/63=1.94 (need >=2) | failed: price +22.3% > +10% spike cap vs scout, 5m now +367% outside +50..+300, buys/sells now 122/63=1.94 < 2

## All checks
- [[Rule F1]] PASS: 5m +282% (need +50..+300), 1h +282% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.56 (need >=0.82)
- [[Rule F3]] PASS: liq $20,032 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 95/45=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.78 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 32s [fresh dexscreener pairs, cf MISS, try 2]: price 6.356e-05->7.776e-05 (+22.3%, need -5%..+10%), liq $20,032->$22,157 (+10.6%, need >=-5%), 5m +367% (need +50..+300), buys/sells 122/63=1.94 (need >=2) | failed: price +22.3% > +10% spike cap vs scout, 5m now +367% outside +50..+300, buys/sells now 122/63=1.94 < 2

## 30-minute tracking
status done, max gain 45.516%, max drawdown 0.0%, 30m change 33.543%, first touch TP, hypothetical exit TP 24.869% → WIN
