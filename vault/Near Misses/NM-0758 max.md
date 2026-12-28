---
near_miss: "NM-0758"
symbol: "max"
contract: "0x08b0F8b030e33e1b9FE7aed004a77008764f3AE5"
detected_at: "2026-12-15T08:09:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/72=1.12 (need >=2)"
margin_diff: -0.875
margin_diff_pct: -43.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.421
max_drawdown_pct: 0.0
chg_30m_pct: 10.421
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.235
hypothetical_outcome: "WIN"
smart_wallet_count: 32
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0758 max

Coin: [[max-08b03ae5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/72=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +166% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $34,359 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/72=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 10.421%, max drawdown 0.0%, 30m change 10.421%, first touch neither, hypothetical exit F6_TIME 8.235% → WIN
