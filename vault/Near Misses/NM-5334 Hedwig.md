---
near_miss: "NM-5334"
symbol: "Hedwig"
contract: "0x1049b47D868b9c7f353Cb52A36FB2Ca8772a5b49"
detected_at: "2026-12-26T23:19:43-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001465->0.0001639 (+11.9%, need -5%..+10%), liq $37,311->$39,518 (+5.9%, need >=-5%), 5m +176% (need +50..+300), buys/sells 88/46=1.91 (need >=2) | failed: price +11.9% > +10% spike cap vs scout, buys/sells now 88/46=1.91 < 2"
margin_diff: 16.88
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.877
max_drawdown_pct: 0.0
chg_30m_pct: 11.877
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.662
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5334 Hedwig

Coin: [[Hedwig-10495b49]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001465->0.0001639 (+11.9%, need -5%..+10%), liq $37,311->$39,518 (+5.9%, need >=-5%), 5m +176% (need +50..+300), buys/sells 88/46=1.91 (need >=2) | failed: price +11.9% > +10% spike cap vs scout, buys/sells now 88/46=1.91 < 2

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $37,311 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 83/41=2.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001465->0.0001639 (+11.9%, need -5%..+10%), liq $37,311->$39,518 (+5.9%, need >=-5%), 5m +176% (need +50..+300), buys/sells 88/46=1.91 (need >=2) | failed: price +11.9% > +10% spike cap vs scout, buys/sells now 88/46=1.91 < 2

## 30-minute tracking
status done, max gain 11.877%, max drawdown 0.0%, 30m change 11.877%, first touch neither, hypothetical exit TIME_30M 9.662% → WIN
