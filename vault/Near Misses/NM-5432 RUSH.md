---
near_miss: "NM-5432"
symbol: "RUSH"
contract: "0xC7BB870e7b437f79754168b2265aA7e3e83F5635"
detected_at: "2026-12-27T18:53:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/52=1.44 (need >=2)"
margin_diff: -0.558
margin_diff_pct: -27.9
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 21.216
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.815
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-5432 RUSH

Coin: [[RUSH-c7bb5635]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/52=1.44 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $40,288 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/52=1.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status tracking, max gain 21.216%, max drawdown 0.0%, 30m change None%, first touch TP, hypothetical exit TP 18.815% → tracking
