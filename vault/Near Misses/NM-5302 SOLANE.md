---
near_miss: "NM-5302"
symbol: "SOLANE"
contract: "0x89784c0925cD83384A1924C17aD3F640E44dba25"
detected_at: "2026-12-26T21:19:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/52=1.67 (need >=2)"
margin_diff: -0.327
margin_diff_pct: -16.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 86.182
max_drawdown_pct: 0.0
chg_30m_pct: 86.182
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 57.972
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5302 SOLANE

Coin: [[SOLANE-8978ba25]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/52=1.67 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $36,123 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/52=1.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 86.182%, max drawdown 0.0%, 30m change 86.182%, first touch TP, hypothetical exit TP 57.972% → WIN
