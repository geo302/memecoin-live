---
near_miss: "NM-0716"
symbol: "ABR"
contract: "0xCf6e3272Ab3D0B6cff9871FC17146Ec0372b2298"
detected_at: "2026-12-14T12:10:26-05:00"
failed_check: "F1"
failed_detail: "5m +326% (need +50..+300), 1h +326% (need <= +3500)"
margin_diff: 26.0
margin_diff_pct: 8.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 418.012
max_drawdown_pct: 0.0
chg_30m_pct: 398.559
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 57.375
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0716 ABR

Coin: [[ABR-cf6e2298]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +326% (need +50..+300), 1h +326% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +326% (need +50..+300), 1h +326% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $20,376 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 38/14=2.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 418.012%, max drawdown 0.0%, 30m change 398.559%, first touch TP, hypothetical exit TP 57.375% → WIN
