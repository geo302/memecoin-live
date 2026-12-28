---
near_miss: "NM-5197"
symbol: "CRYPTOKOIN"
contract: "0x8E5C21F8FA3670c274c9324F5d002be417b68235"
detected_at: "2026-12-26T15:22:27-05:00"
failed_check: "F1"
failed_detail: "5m +315% (need +50..+300), 1h +315% (need <= +3500)"
margin_diff: 15.0
margin_diff_pct: 5.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 61.36
max_drawdown_pct: 0.0
chg_30m_pct: 14.269
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.83
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5197 CRYPTOKOIN

Coin: [[CRYPTOKOIN-8e5c8235]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +315% (need +50..+300), 1h +315% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +315% (need +50..+300), 1h +315% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $20,896 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 72/26=2.77 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 61.36%, max drawdown 0.0%, 30m change 14.269%, first touch TP, hypothetical exit TP 22.83% → WIN
