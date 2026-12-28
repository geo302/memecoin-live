---
near_miss: "NM-5177"
symbol: "UBERDRIVER"
contract: "0x5F64125A972De9e07047b8798675D469B8a52f6a"
detected_at: "2026-12-26T14:34:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 120/71=1.69 (need >=2)"
margin_diff: -0.31
margin_diff_pct: -15.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.351
max_drawdown_pct: 0.0
chg_30m_pct: 32.351
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.825
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5177 UBERDRIVER

Coin: [[UBERDRIVER-5f642f6a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 120/71=1.69 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +157% (need +50..+300), 1h +157% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $38,102 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 120/71=1.69 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 32.351%, max drawdown 0.0%, 30m change 32.351%, first touch TP, hypothetical exit TP 23.825% → WIN
