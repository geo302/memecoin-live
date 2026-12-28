---
near_miss: "NM-2885"
symbol: "InkLaunch"
contract: "0x795fe24eDc112DB8C73E049057D93Fafbf15169E"
detected_at: "2026-12-20T17:49:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/63=1.16 (need >=2)"
margin_diff: -0.841
margin_diff_pct: -42.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.871
max_drawdown_pct: -12.219
chg_30m_pct: 19.871
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.957
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2885 InkLaunch

Coin: [[InkLaunch-795f169e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/63=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $37,741 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/63=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 19.871%, max drawdown -12.219%, 30m change 19.871%, first touch SL, hypothetical exit STOP -13.957% → LOSS
