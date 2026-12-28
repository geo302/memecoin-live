---
near_miss: "NM-5392"
symbol: "BridgePad"
contract: "0x942470F9BD38D37Ab7E848B27a43bB041bf661d6"
detected_at: "2026-12-27T07:21:52-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001952->0.0002328 (+19.3%, need -5%..+10%), liq $43,277->$47,255 (+9.2%, need >=-5%), 5m +289% (need +50..+300), buys/sells 160/90=1.78 (need >=2) | failed: price +19.3% > +10% spike cap vs scout, buys/sells now 160/90=1.78 < 2"
margin_diff: 24.26
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.236
max_drawdown_pct: 0.0
chg_30m_pct: 45.236
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.288
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5392 BridgePad

Coin: [[BridgePad-942461d6]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001952->0.0002328 (+19.3%, need -5%..+10%), liq $43,277->$47,255 (+9.2%, need >=-5%), 5m +289% (need +50..+300), buys/sells 160/90=1.78 (need >=2) | failed: price +19.3% > +10% spike cap vs scout, buys/sells now 160/90=1.78 < 2

## All checks
- [[Rule F1]] PASS: 5m +226% (need +50..+300), 1h +226% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $43,277 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 133/65=2.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001952->0.0002328 (+19.3%, need -5%..+10%), liq $43,277->$47,255 (+9.2%, need >=-5%), 5m +289% (need +50..+300), buys/sells 160/90=1.78 (need >=2) | failed: price +19.3% > +10% spike cap vs scout, buys/sells now 160/90=1.78 < 2

## 30-minute tracking
status done, max gain 45.236%, max drawdown 0.0%, 30m change 45.236%, first touch TP, hypothetical exit TP 37.288% → WIN
