---
near_miss: "NM-3610"
symbol: "KISHU"
contract: "0xdb1c4eC64644c21E1B49508295d649F4b27A445b"
detected_at: "2026-12-22T17:27:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/55=1.31 (need >=2)"
margin_diff: -0.691
margin_diff_pct: -34.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.226
max_drawdown_pct: 0.0
chg_30m_pct: 17.226
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.905
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3610 KISHU

Coin: [[KISHU-db1c445b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/55=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $41,530 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/55=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 17.226%, max drawdown 0.0%, 30m change 17.226%, first touch neither, hypothetical exit TIME_30M 14.905% → WIN
