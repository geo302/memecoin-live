---
near_miss: "NM-2698"
symbol: "KIN3TIQ"
contract: "0xd53aaE674A176565019D23cD718d19E65006395E"
detected_at: "2026-12-20T09:03:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/68=1.10 (need >=2)"
margin_diff: -0.897
margin_diff_pct: -44.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.239
max_drawdown_pct: 0.0
chg_30m_pct: 32.239
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.379
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2698 KIN3TIQ

Coin: [[KIN3TIQ-d53a395e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/68=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $37,157 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/68=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 32.239%, max drawdown 0.0%, 30m change 32.239%, first touch TP, hypothetical exit TP 23.379% → WIN
