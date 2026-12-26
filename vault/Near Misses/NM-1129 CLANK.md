---
near_miss: "NM-1129"
symbol: "CLANK"
contract: "0x6843729a4892292BCDF4B718a3b6C5E0C2763B45"
detected_at: "2026-12-16T14:18:08-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.50 (need >=0.82)"
margin_diff: -0.318
margin_diff_pct: -38.78
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 89.543
max_drawdown_pct: -0.102
chg_30m_pct: 68.799
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.049
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1129 CLANK

Coin: [[CLANK-68433b45]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.50 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +120% (need +50..+300), 1h +120% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.50 (need >=0.82)
- [[Rule F3]] PASS: liq $26,656 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 34/17=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 89.543%, max drawdown -0.102%, 30m change 68.799%, first touch TP, hypothetical exit TP 26.049% → WIN
