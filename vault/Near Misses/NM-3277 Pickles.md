---
near_miss: "NM-3277"
symbol: "Pickles"
contract: "0x816f3463aCcA9cf9dE95842a3fC079D042f43741"
detected_at: "2026-12-21T21:25:01-05:00"
failed_check: "F1"
failed_detail: "5m +422% (need +50..+300), 1h +422% (need <= +3500)"
margin_diff: 122.0
margin_diff_pct: 40.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 127.125
max_drawdown_pct: 0.0
chg_30m_pct: 127.125
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.683
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3277 Pickles

Coin: [[Pickles-816f3741]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +422% (need +50..+300), 1h +422% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +422% (need +50..+300), 1h +422% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $26,588 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 52/23=2.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 127.125%, max drawdown 0.0%, 30m change 127.125%, first touch TP, hypothetical exit TP 34.683% → WIN
