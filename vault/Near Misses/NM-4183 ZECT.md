---
near_miss: "NM-4183"
symbol: "ZECT"
contract: "0xdbEA84c984E5C57bD3eF450D8884C01008105A48"
detected_at: "2026-12-24T04:20:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/58=1.10 (need >=2)"
margin_diff: -0.897
margin_diff_pct: -44.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.451
max_drawdown_pct: 0.0
chg_30m_pct: 29.451
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.769
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4183 ZECT

Coin: [[ZECT-dbea5a48]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/58=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $39,544 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/58=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 29.451%, max drawdown 0.0%, 30m change 29.451%, first touch TP, hypothetical exit TP 26.769% → WIN
