---
near_miss: "NM-0086"
symbol: "CookingCat"
contract: "0xb902E88074aF046cF38e95faFd3663Df5297029c"
detected_at: "2026-12-01T10:02:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 303/176=1.72 (need >=2)"
margin_diff: -0.278
margin_diff_pct: -13.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -56.438
chg_30m_pct: -53.972
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -44.065
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0086 CookingCat

Coin: [[CookingCat-b902029c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 303/176=1.72 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.13% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 3.01 (need >=0.82)
- [[Rule F3]] PASS: liq $69,513 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 303/176=1.72 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -56.438%, 30m change -53.972%, first touch SL, hypothetical exit STOP -44.065% → LOSS
