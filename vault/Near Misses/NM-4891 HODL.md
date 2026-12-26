---
near_miss: "NM-4891"
symbol: "HODL"
contract: "0x98a276F1e7A851AdA61CA35E7c8207BA1508A702"
detected_at: "2026-12-25T22:36:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/43=1.33 (need >=2)"
margin_diff: -0.674
margin_diff_pct: -33.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.355
max_drawdown_pct: 0.0
chg_30m_pct: 3.355
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.309
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4891 HODL

Coin: [[HODL-98a2a702]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/43=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +157% (need +50..+300), 1h +157% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $37,911 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/43=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 3.355%, max drawdown 0.0%, 30m change 3.355%, first touch neither, hypothetical exit F6_TIME 1.309% → WIN
