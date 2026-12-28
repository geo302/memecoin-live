---
near_miss: "NM-5418"
symbol: "USOV"
contract: "0xCFd7F03D4cB64b6b018EcB95133a9C8fA199cE1C"
detected_at: "2026-12-27T17:24:42-05:00"
failed_check: "F8"
failed_detail: "[pause-restarted x1: on-chain 9.04883e-05->9.03293e-05] F8 FAIL recheck 765s [fresh dexscreener pairs, cf MISS, try 1]: price 4.475e-05->9.04e-05 (-0.2%, need -5%..+10%), liq $37,472->$60,305 (+0.0%, need >=-5%), 5m +0% (need +50..+300), buys/sells 158/77=2.05 (need >=2) | failed: 5m now +0% outside +50..+300"
margin_diff: 4.82
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 102.011
max_drawdown_pct: 0.0
chg_30m_pct: 102.011
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 98.011
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5418 USOV

Coin: [[USOV-cfd7ce1c]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: [pause-restarted x1: on-chain 9.04883e-05->9.03293e-05] F8 FAIL recheck 765s [fresh dexscreener pairs, cf MISS, try 1]: price 4.475e-05->9.04e-05 (-0.2%, need -5%..+10%), liq $37,472->$60,305 (+0.0%, need >=-5%), 5m +0% (need +50..+300), buys/sells 158/77=2.05 (need >=2) | failed: 5m now +0% outside +50..+300

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $37,472 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 83/36=2.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: [pause-restarted x1: on-chain 9.04883e-05->9.03293e-05] F8 FAIL recheck 765s [fresh dexscreener pairs, cf MISS, try 1]: price 4.475e-05->9.04e-05 (-0.2%, need -5%..+10%), liq $37,472->$60,305 (+0.0%, need >=-5%), 5m +0% (need +50..+300), buys/sells 158/77=2.05 (need >=2) | failed: 5m now +0% outside +50..+300

## 30-minute tracking
status done, max gain 102.011%, max drawdown 0.0%, 30m change 102.011%, first touch TP, hypothetical exit TP 98.011% → WIN
