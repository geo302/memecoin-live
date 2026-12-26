---
near_miss: "NM-2651"
symbol: "QUADRA"
contract: "0x2166999a8295F0f159ab5a00659Ce93D4c8007B9"
detected_at: "2026-12-20T06:27:29-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.689e-05->3.529e-05 (-4.3%, need -5%..+10%), liq $24,230->$23,392 (-3.5%, need >=-5%), 5m +83.73% (need +50..+300), buys/sells 52/27=1.93 (need >=2) | failed: buys/sells now 52/27=1.93 < 2"
margin_diff: 0.66
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 77.582
max_drawdown_pct: -23.34
chg_30m_pct: -23.34
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.037
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-2651 QUADRA

Coin: [[QUADRA-216607b9]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.689e-05->3.529e-05 (-4.3%, need -5%..+10%), liq $24,230->$23,392 (-3.5%, need >=-5%), 5m +83.73% (need +50..+300), buys/sells 52/27=1.93 (need >=2) | failed: buys/sells now 52/27=1.93 < 2

## All checks
- [[Rule F1]] PASS: 5m +67.27% (need +50..+300), 1h +496% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $24,230 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 48/23=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.689e-05->3.529e-05 (-4.3%, need -5%..+10%), liq $24,230->$23,392 (-3.5%, need >=-5%), 5m +83.73% (need +50..+300), buys/sells 52/27=1.93 (need >=2) | failed: buys/sells now 52/27=1.93 < 2

## 30-minute tracking
status done, max gain 77.582%, max drawdown -23.34%, 30m change -23.34%, first touch TP, hypothetical exit TP 19.037% → WIN
