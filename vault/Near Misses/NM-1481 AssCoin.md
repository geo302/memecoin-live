---
near_miss: "NM-1481"
symbol: "AssCoin"
contract: "0x3B1467dACFaC883A234eC3c417E1d1b3749B233b"
detected_at: "2026-12-17T14:19:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/60=1.15 (need >=2)"
margin_diff: -0.85
margin_diff_pct: -42.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.016
max_drawdown_pct: 0.0
chg_30m_pct: 28.016
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.247
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1481 AssCoin

Coin: [[AssCoin-3b14233b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/60=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $36,868 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/60=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 28.016%, max drawdown 0.0%, 30m change 28.016%, first touch TP, hypothetical exit TP 20.247% → WIN
