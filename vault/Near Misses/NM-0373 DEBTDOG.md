---
near_miss: "NM-0373"
symbol: "DEBTDOG"
contract: "0x8248aC770e868c360f2DFc961F5FE434a979Df78"
detected_at: "2026-12-10T04:46:53-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 2.551e-05->3.248e-05 (+27.3%, need -5%..+10%), liq $20,008->$23,663 (+18.3%, need >=-5%), 5m +345% (need +50..+300), buys/sells 56/26=2.15 (need >=2) | failed: price +27.3% > +10% spike cap vs scout, 5m now +345% outside +50..+300"
margin_diff: 32.32
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 184.869
max_drawdown_pct: 0.0
chg_30m_pct: 184.869
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.801
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-0373 DEBTDOG

Coin: [[DEBTDOG-8248df78]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 2.551e-05->3.248e-05 (+27.3%, need -5%..+10%), liq $20,008->$23,663 (+18.3%, need >=-5%), 5m +345% (need +50..+300), buys/sells 56/26=2.15 (need >=2) | failed: price +27.3% > +10% spike cap vs scout, 5m now +345% outside +50..+300

## All checks
- [[Rule F1]] PASS: 5m +249% (need +50..+300), 1h +249% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.38 (need >=0.82)
- [[Rule F3]] PASS: liq $20,008 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 48/22=2.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 2.551e-05->3.248e-05 (+27.3%, need -5%..+10%), liq $20,008->$23,663 (+18.3%, need >=-5%), 5m +345% (need +50..+300), buys/sells 56/26=2.15 (need >=2) | failed: price +27.3% > +10% spike cap vs scout, 5m now +345% outside +50..+300

## 30-minute tracking
status done, max gain 184.869%, max drawdown 0.0%, 30m change 184.869%, first touch TP, hypothetical exit TP 24.801% → WIN
