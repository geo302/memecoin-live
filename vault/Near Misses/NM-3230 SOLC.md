---
near_miss: "NM-3230"
symbol: "SOLC"
contract: "0x1D035aFD0D18C31132c79Cd8A81B6676E3260F6E"
detected_at: "2026-12-21T17:50:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/54=1.15 (need >=2)"
margin_diff: -0.852
margin_diff_pct: -42.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.23
max_drawdown_pct: 0.0
chg_30m_pct: 17.23
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.909
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3230 SOLC

Coin: [[SOLC-1d030f6e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/54=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $37,451 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/54=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 17.23%, max drawdown 0.0%, 30m change 17.23%, first touch neither, hypothetical exit TIME_30M 14.909% → WIN
