---
near_miss: "NM-3548"
symbol: "Galois"
contract: "0xBBbd22Ee526c86ACb1037B9Abbda52849BE8078f"
detected_at: "2026-12-22T13:26:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/60=1.23 (need >=2)"
margin_diff: -0.767
margin_diff_pct: -38.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.03
max_drawdown_pct: 0.0
chg_30m_pct: 19.03
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.673
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3548 Galois

Coin: [[Galois-bbbd078f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/60=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $37,879 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/60=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 19.03%, max drawdown 0.0%, 30m change 19.03%, first touch neither, hypothetical exit TIME_30M 16.673% → WIN
