---
near_miss: "NM-3481"
symbol: "FLCA"
contract: "0xb2000000000000000000004c9e1B4DE2D0AaAbd2"
detected_at: "2026-12-22T08:36:50-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.33 (need >=0.82)"
margin_diff: -0.487
margin_diff_pct: -59.39
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.617
max_drawdown_pct: 0.0
chg_30m_pct: 45.617
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.056
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3481 FLCA

Coin: [[FLCA-b200abd2]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.33 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +298% (need +50..+300), 1h +298% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.33 (need >=0.82)
- [[Rule F3]] PASS: liq $43,816 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 26/3=8.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 45.617%, max drawdown 0.0%, 30m change 45.617%, first touch TP, hypothetical exit TP 19.056% → WIN
