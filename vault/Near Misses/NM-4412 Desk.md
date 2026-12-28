---
near_miss: "NM-4412"
symbol: "Desk"
contract: "0x9ea73a97cFBD5DE0AE336520B0cF660F35E37B4C"
detected_at: "2026-12-24T17:37:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/45=1.40 (need >=2)"
margin_diff: -0.6
margin_diff_pct: -30.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -6.462
chg_30m_pct: -6.462
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.314
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4412 Desk

Coin: [[Desk-9ea77b4c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/45=1.40 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $42,812 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/45=1.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -6.462%, 30m change -6.462%, first touch neither, hypothetical exit F6_TIME -8.314% → LOSS
