---
near_miss: "NM-1392"
symbol: "Lab"
contract: "0x9Ba07bD05c3fD871a5C8809Aab1D6a4ac4fba2BC"
detected_at: "2026-12-17T08:44:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/66=1.14 (need >=2)"
margin_diff: -0.864
margin_diff_pct: -43.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.482
max_drawdown_pct: 0.0
chg_30m_pct: 10.482
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.294
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1392 Lab

Coin: [[Lab-9ba0a2bc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/66=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $36,505 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/66=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 10.482%, max drawdown 0.0%, 30m change 10.482%, first touch neither, hypothetical exit F6_TIME 8.294% → WIN
