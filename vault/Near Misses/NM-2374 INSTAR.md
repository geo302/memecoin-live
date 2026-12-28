---
near_miss: "NM-2374"
symbol: "INSTAR"
contract: "0x8a8b1aF9C01bCA3Ded1f9E561AE0a75981AFe45F"
detected_at: "2026-12-19T15:44:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/70=1.16 (need >=2)"
margin_diff: -0.843
margin_diff_pct: -42.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.88
max_drawdown_pct: 0.0
chg_30m_pct: 5.18
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 3.097
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2374 INSTAR

Coin: [[INSTAR-8a8be45f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/70=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $39,087 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/70=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 16.88%, max drawdown 0.0%, 30m change 5.18%, first touch neither, hypothetical exit TIME_30M 3.097% → WIN
