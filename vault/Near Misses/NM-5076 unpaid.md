---
near_miss: "NM-5076"
symbol: "unpaid"
contract: "0xc8641Ace9a8eFD91A85BE1201e1a2c840e0729e5"
detected_at: "2026-12-26T08:47:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 144/109=1.32 (need >=2)"
margin_diff: -0.679
margin_diff_pct: -33.95
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: null
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-5076 unpaid

Coin: [[unpaid-c86429e5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 144/109=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +256% (need +50..+300), 1h +513% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.96 (need >=0.82)
- [[Rule F3]] PASS: liq $25,348 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 144/109=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status tracking, max gain 0.0%, max drawdown 0.0%, 30m change None%, first touch None, hypothetical exit F6_TIME -1.98% → tracking
