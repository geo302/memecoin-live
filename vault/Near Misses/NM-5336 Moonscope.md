---
near_miss: "NM-5336"
symbol: "Moonscope"
contract: "0x7fd638e15E9EFDA4346A9759ea3C9CDC676184C2"
detected_at: "2026-12-26T23:24:03-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.482e-05->8.367e-05 (+29.1%, need -5%..+10%), liq $20,246->$23,011 (+13.7%, need >=-5%), 5m +402% (need +50..+300), buys/sells 109/53=2.06 (need >=2) | failed: price +29.1% > +10% spike cap vs scout, 5m now +402% outside +50..+300"
margin_diff: 34.08
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.116
max_drawdown_pct: 0.0
chg_30m_pct: 49.892
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.645
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5336 Moonscope

Coin: [[Moonscope-7fd684c2]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.482e-05->8.367e-05 (+29.1%, need -5%..+10%), liq $20,246->$23,011 (+13.7%, need >=-5%), 5m +402% (need +50..+300), buys/sells 109/53=2.06 (need >=2) | failed: price +29.1% > +10% spike cap vs scout, 5m now +402% outside +50..+300

## All checks
- [[Rule F1]] PASS: 5m +289% (need +50..+300), 1h +289% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $20,246 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 79/33=2.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.482e-05->8.367e-05 (+29.1%, need -5%..+10%), liq $20,246->$23,011 (+13.7%, need >=-5%), 5m +402% (need +50..+300), buys/sells 109/53=2.06 (need >=2) | failed: price +29.1% > +10% spike cap vs scout, 5m now +402% outside +50..+300

## 30-minute tracking
status done, max gain 53.116%, max drawdown 0.0%, 30m change 49.892%, first touch TP, hypothetical exit TP 34.645% → WIN
