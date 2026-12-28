---
near_miss: "NM-3338"
symbol: "Pilly"
contract: "0x166B1A5e5769e0C05F9Fbe2b698F98970ec21FB8"
detected_at: "2026-12-22T00:39:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/58=1.19 (need >=2)"
margin_diff: -0.81
margin_diff_pct: -40.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.545
max_drawdown_pct: 0.0
chg_30m_pct: 39.545
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.821
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3338 Pilly

Coin: [[Pilly-166b1fb8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/58=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $37,839 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/58=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 39.545%, max drawdown 0.0%, 30m change 39.545%, first touch TP, hypothetical exit TP 23.821% → WIN
