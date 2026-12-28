---
near_miss: "NM-4946"
symbol: "FMM"
contract: "0xF2e02EDCD28A64e461d6597383bc715Be85a54A2"
detected_at: "2026-12-26T01:09:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/48=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 59.761
max_drawdown_pct: 0.0
chg_30m_pct: 52.281
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 56.597
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4946 FMM

Coin: [[FMM-f2e054a2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/48=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +128% (need +50..+300), 1h +128% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $35,406 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/48=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 59.761%, max drawdown 0.0%, 30m change 52.281%, first touch TP, hypothetical exit TP 56.597% → WIN
