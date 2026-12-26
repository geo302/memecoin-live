---
near_miss: "NM-5070"
symbol: "NEWEDEN"
contract: "0x0c96FdE03f12f985D8A67C97Ce271a3251f0d4B0"
detected_at: "2026-12-26T08:34:35-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.77 (need >=0.82)"
margin_diff: -0.054
margin_diff_pct: -6.59
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 98.463
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.367
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "tracking"]
---
# Near miss NM-5070 NEWEDEN

Coin: [[NEWEDEN-0c96d4b0]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.77 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +129% (need +50..+300), 1h +577% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.77 (need >=0.82)
- [[Rule F3]] PASS: liq $33,161 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 64/23=2.78 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status tracking, max gain 98.463%, max drawdown 0.0%, 30m change None%, first touch TP, hypothetical exit TP 21.367% → tracking
