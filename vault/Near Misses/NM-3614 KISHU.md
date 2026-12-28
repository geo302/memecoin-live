---
near_miss: "NM-3614"
symbol: "KISHU"
contract: "0x87406F9de732Bf7a02d614d718B979EA2D371d28"
detected_at: "2026-12-22T17:34:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/63=1.16 (need >=2)"
margin_diff: -0.841
margin_diff_pct: -42.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.905
max_drawdown_pct: -8.472
chg_30m_pct: -8.472
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -10.285
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3614 KISHU

Coin: [[KISHU-87401d28]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/63=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +247% (need +50..+300), 1h +247% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $43,663 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/63=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 6.905%, max drawdown -8.472%, 30m change -8.472%, first touch neither, hypothetical exit F6_TIME -10.285% → LOSS
