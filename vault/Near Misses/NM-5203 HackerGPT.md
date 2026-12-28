---
near_miss: "NM-5203"
symbol: "HackerGPT"
contract: "0x525c0f9e29a3Be292Db3c8E88907C016C0462d0D"
detected_at: "2026-12-26T15:36:01-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.34e-05->8.415e-05 (+32.7%, need -5%..+10%), liq $20,024->$23,069 (+15.2%, need >=-5%), 5m +405% (need +50..+300), buys/sells 115/61=1.89 (need >=2) | failed: price +32.7% > +10% spike cap vs scout, 5m now +405% outside +50..+300, buys/sells now 115/61=1.89 < 2"
margin_diff: 37.73
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 71.293
max_drawdown_pct: -18.912
chg_30m_pct: -18.912
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 43.953
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5203 HackerGPT

Coin: [[HackerGPT-525c2d0d]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.34e-05->8.415e-05 (+32.7%, need -5%..+10%), liq $20,024->$23,069 (+15.2%, need >=-5%), 5m +405% (need +50..+300), buys/sells 115/61=1.89 (need >=2) | failed: price +32.7% > +10% spike cap vs scout, 5m now +405% outside +50..+300, buys/sells now 115/61=1.89 < 2

## All checks
- [[Rule F1]] PASS: 5m +281% (need +50..+300), 1h +281% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $20,024 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 62/27=2.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.34e-05->8.415e-05 (+32.7%, need -5%..+10%), liq $20,024->$23,069 (+15.2%, need >=-5%), 5m +405% (need +50..+300), buys/sells 115/61=1.89 (need >=2) | failed: price +32.7% > +10% spike cap vs scout, 5m now +405% outside +50..+300, buys/sells now 115/61=1.89 < 2

## 30-minute tracking
status done, max gain 71.293%, max drawdown -18.912%, 30m change -18.912%, first touch TP, hypothetical exit TP 43.953% → WIN
