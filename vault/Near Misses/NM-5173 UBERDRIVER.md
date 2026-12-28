---
near_miss: "NM-5173"
symbol: "UBERDRIVER"
contract: "0x03A3841DdC9bB8938D6522CeD4b5e875546128e6"
detected_at: "2026-12-26T14:26:18-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.51e-05->6.86e-05 (+5.4%, need -5%..+10%), liq $20,292->$20,829 (+2.6%, need >=-5%), 5m +312% (need +50..+300), buys/sells 80/35=2.29 (need >=2) | failed: 5m now +312% outside +50..+300"
margin_diff: 10.38
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.711
chg_30m_pct: -7.711
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.539
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "loss"]
---
# Near miss NM-5173 UBERDRIVER

Coin: [[UBERDRIVER-03a328e6]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.51e-05->6.86e-05 (+5.4%, need -5%..+10%), liq $20,292->$20,829 (+2.6%, need >=-5%), 5m +312% (need +50..+300), buys/sells 80/35=2.29 (need >=2) | failed: 5m now +312% outside +50..+300

## All checks
- [[Rule F1]] PASS: 5m +291% (need +50..+300), 1h +291% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $20,292 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 55/23=2.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.51e-05->6.86e-05 (+5.4%, need -5%..+10%), liq $20,292->$20,829 (+2.6%, need >=-5%), 5m +312% (need +50..+300), buys/sells 80/35=2.29 (need >=2) | failed: 5m now +312% outside +50..+300

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.711%, 30m change -7.711%, first touch neither, hypothetical exit F6_TIME -9.539% → LOSS
