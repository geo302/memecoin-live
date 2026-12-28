---
near_miss: "NM-0161"
symbol: "Pinu"
contract: "0x270415b3094d0858cD5bCb91ac910859Ec936439"
detected_at: "2026-12-06T00:12:15-05:00"
failed_check: "F1"
failed_detail: "5m +702% (need +50..+150)"
margin_diff: 552.0
margin_diff_pct: 368.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 145.347
max_drawdown_pct: -99.664
chg_30m_pct: -99.664
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.229
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0161 Pinu

Coin: [[Pinu-27046439]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +702% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +702% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 4.36 (need >=0.82)
- [[Rule F3]] PASS: liq $46,464 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 403/166=2.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 145.347%, max drawdown -99.664%, 30m change -99.664%, first touch TP, hypothetical exit TP 28.229% → WIN
