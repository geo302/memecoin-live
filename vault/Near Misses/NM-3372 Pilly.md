---
near_miss: "NM-3372"
symbol: "Pilly"
contract: "0x10F49e4b2B02d0fc91eE378febE5B0DC00504c76"
detected_at: "2026-12-22T02:49:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/65=1.15 (need >=2)"
margin_diff: -0.846
margin_diff_pct: -42.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.388
max_drawdown_pct: 0.0
chg_30m_pct: 26.388
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.317
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3372 Pilly

Coin: [[Pilly-10f44c76]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/65=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $35,697 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/65=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 26.388%, max drawdown 0.0%, 30m change 26.388%, first touch TP, hypothetical exit TP 19.317% → WIN
