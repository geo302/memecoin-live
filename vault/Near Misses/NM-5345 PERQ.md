---
near_miss: "NM-5345"
symbol: "PERQ"
contract: "0x89e765bA5F94E2cfc9a358553F7Be26a362e8931"
detected_at: "2026-12-26T23:49:07-05:00"
failed_check: "F3"
failed_detail: "liq $18,610 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -1390
margin_diff_pct: -6.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 66.819
max_drawdown_pct: 0.0
chg_30m_pct: 31.021
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 63.516
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5345 PERQ

Coin: [[PERQ-89e78931]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $18,610 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +228% (need +50..+300), 1h +228% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.24 (need >=0.82)
- [[Rule F3]] FAIL: liq $18,610 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 72/28=2.57 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 66.819%, max drawdown 0.0%, 30m change 31.021%, first touch TP, hypothetical exit TP 63.516% → WIN
