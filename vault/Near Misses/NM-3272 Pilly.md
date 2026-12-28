---
near_miss: "NM-3272"
symbol: "Pilly"
contract: "0xf6d6f6698c34058936A05397163f8CC4c149492E"
detected_at: "2026-12-21T21:00:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/73=1.01 (need >=2)"
margin_diff: -0.986
margin_diff_pct: -49.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.501
max_drawdown_pct: 0.0
chg_30m_pct: 33.501
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.857
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3272 Pilly

Coin: [[Pilly-f6d6492e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/73=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +114% (need +50..+300), 1h +114% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.24 (need >=0.82)
- [[Rule F3]] PASS: liq $32,687 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/73=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 33.501%, max drawdown 0.0%, 30m change 33.501%, first touch TP, hypothetical exit TP 30.857% → WIN
