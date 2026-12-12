---
near_miss: "NM-0457"
symbol: "ACR"
contract: "0x22a4D11ea9A1c038C0DA1E6ec58EC40471C38C9c"
detected_at: "2026-12-12T08:49:32-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.492e-05->6.74e-05 (+3.8%, need -5%..+10%), liq $36,348->$37,208 (+2.4%, need >=-5%), 5m +45.39% (need +50..+300), buys/sells 72/35=2.06 (need >=2) | failed: 5m now +45.39% outside +50..+300"
margin_diff: 8.82
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 168.176
max_drawdown_pct: 0.0
chg_30m_pct: 82.378
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 46.501
hypothetical_outcome: "WIN"
smart_wallet_count: 39
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-0457 ACR

Coin: [[ACR-22a48c9c]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.492e-05->6.74e-05 (+3.8%, need -5%..+10%), liq $36,348->$37,208 (+2.4%, need >=-5%), 5m +45.39% (need +50..+300), buys/sells 72/35=2.06 (need >=2) | failed: 5m now +45.39% outside +50..+300

## All checks
- [[Rule F1]] PASS: 5m +51.92% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $36,348 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 70/35=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.98 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.492e-05->6.74e-05 (+3.8%, need -5%..+10%), liq $36,348->$37,208 (+2.4%, need >=-5%), 5m +45.39% (need +50..+300), buys/sells 72/35=2.06 (need >=2) | failed: 5m now +45.39% outside +50..+300

## 30-minute tracking
status done, max gain 168.176%, max drawdown 0.0%, 30m change 82.378%, first touch TP, hypothetical exit TP 46.501% → WIN
