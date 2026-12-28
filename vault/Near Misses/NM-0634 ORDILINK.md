---
near_miss: "NM-0634"
symbol: "ORDILINK"
contract: "0x8DF2AC187D9Af94Cbd60b731C7d25bF38AB14654"
detected_at: "2026-12-13T12:41:39-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0003337->0.0003867 (+15.9%, need -5%..+10%), liq $21,098->$23,180 (+9.9%, need >=-5%), 5m +149% (need +50..+300), buys/sells 67/34=1.97 (need >=2) | failed: price +15.9% > +10% spike cap vs scout, buys/sells now 67/34=1.97 < 2"
margin_diff: 20.88
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 160.593
max_drawdown_pct: -4.975
chg_30m_pct: 58.825
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -0.688
hypothetical_outcome: "LOSS"
smart_wallet_count: 24
tags: ["near-miss", "failed/F8", "loss"]
---
# Near miss NM-0634 ORDILINK

Coin: [[ORDILINK-8df24654]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0003337->0.0003867 (+15.9%, need -5%..+10%), liq $21,098->$23,180 (+9.9%, need >=-5%), 5m +149% (need +50..+300), buys/sells 67/34=1.97 (need >=2) | failed: price +15.9% > +10% spike cap vs scout, buys/sells now 67/34=1.97 < 2

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +546% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $21,098 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 64/32=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.87 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0003337->0.0003867 (+15.9%, need -5%..+10%), liq $21,098->$23,180 (+9.9%, need >=-5%), 5m +149% (need +50..+300), buys/sells 67/34=1.97 (need >=2) | failed: price +15.9% > +10% spike cap vs scout, buys/sells now 67/34=1.97 < 2

## 30-minute tracking
status done, max gain 160.593%, max drawdown -4.975%, 30m change 58.825%, first touch TP, hypothetical exit BREAKEVEN -0.688% → LOSS
