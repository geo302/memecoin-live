---
near_miss: "NM-5154"
symbol: "Utopia"
contract: "0x942944bd83a97126f502E556969C437c9c90D577"
detected_at: "2026-12-26T13:39:17-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.206
margin_diff_pct: -25.12
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 81.861
max_drawdown_pct: 0.0
chg_30m_pct: 71.451
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 56.538
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5154 Utopia

Coin: [[Utopia-9429d577]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +113% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $34,747 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 71/29=2.45 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 81.861%, max drawdown 0.0%, 30m change 71.451%, first touch TP, hypothetical exit TP 56.538% → WIN
