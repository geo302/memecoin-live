---
near_miss: "NM-5050"
symbol: "DEX"
contract: "0x9eCEED50Fc9a4199A28b5E3fe49D3677b2c2e4C5"
detected_at: "2026-12-26T07:13:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/68=1.38 (need >=2)"
margin_diff: -0.618
margin_diff_pct: -30.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.263
max_drawdown_pct: 0.0
chg_30m_pct: 39.263
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.505
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5050 DEX

Coin: [[DEX-9ecee4c5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/68=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +267% (need +50..+300), 1h +267% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $45,329 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/68=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.78 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 39.263%, max drawdown 0.0%, 30m change 39.263%, first touch TP, hypothetical exit TP 36.505% → WIN
