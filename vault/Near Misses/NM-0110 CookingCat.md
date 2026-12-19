---
near_miss: "NM-0110"
symbol: "CookingCat"
contract: "0xaCF4c7d40c8aB561773B1a8B2f3De1df291C4B9b"
detected_at: "2026-12-03T07:58:36-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.64 (need >=0.82)"
margin_diff: -0.176
margin_diff_pct: -21.46
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 57.316
max_drawdown_pct: 0.0
chg_30m_pct: 57.316
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.419
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0110 CookingCat

Coin: [[CookingCat-acf44b9b]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.64 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +130% (need +50..+150)
- [[Rule F2]] FAIL: vol1h/liq 0.64 (need >=0.82)
- [[Rule F3]] PASS: liq $30,657 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 28/11=2.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 57.316%, max drawdown 0.0%, 30m change 57.316%, first touch TP, hypothetical exit TP 30.419% → WIN
