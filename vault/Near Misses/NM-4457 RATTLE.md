---
near_miss: "NM-4457"
symbol: "RATTLE"
contract: "0xb200000000000000000000a79bbFdE5423Ea35a8"
detected_at: "2026-12-24T20:09:14-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.65e-05->5.392e-05 (-18.9%, need -5%..+10%), liq $59,940->$50,862 (-15.1%, need >=-5%), 5m +72.55% (need +50..+300), buys/sells 62/35=1.77 (need >=2) | failed: price -18.9% < -5% vs scout, liq -15.1% < -5% vs scout, buys/sells now 62/35=1.77 < 2"
margin_diff: -13.92
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 60.902
max_drawdown_pct: -13.519
chg_30m_pct: 60.902
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.231
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "loss"]
---
# Near miss NM-4457 RATTLE

Coin: [[RATTLE-b20035a8]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.65e-05->5.392e-05 (-18.9%, need -5%..+10%), liq $59,940->$50,862 (-15.1%, need >=-5%), 5m +72.55% (need +50..+300), buys/sells 62/35=1.77 (need >=2) | failed: price -18.9% < -5% vs scout, liq -15.1% < -5% vs scout, buys/sells now 62/35=1.77 < 2

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +113% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $59,940 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/28=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.65e-05->5.392e-05 (-18.9%, need -5%..+10%), liq $59,940->$50,862 (-15.1%, need >=-5%), 5m +72.55% (need +50..+300), buys/sells 62/35=1.77 (need >=2) | failed: price -18.9% < -5% vs scout, liq -15.1% < -5% vs scout, buys/sells now 62/35=1.77 < 2

## 30-minute tracking
status done, max gain 60.902%, max drawdown -13.519%, 30m change 60.902%, first touch SL, hypothetical exit STOP -15.231% → LOSS
