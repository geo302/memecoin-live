---
near_miss: "NM-2553"
symbol: "INSTAR"
contract: "0xbCA9aDF0b443676C517C5b54f420f6402749f5D5"
detected_at: "2026-12-20T01:13:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/66=1.12 (need >=2)"
margin_diff: -0.879
margin_diff_pct: -43.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.437
max_drawdown_pct: 0.0
chg_30m_pct: 24.437
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.973
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2553 INSTAR

Coin: [[INSTAR-bca9f5d5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/66=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $38,605 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/66=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 24.437%, max drawdown 0.0%, 30m change 24.437%, first touch TP, hypothetical exit TP 21.973% → WIN
