---
near_miss: "NM-3981"
symbol: "UNZIP"
contract: "0x2B35bCbb011EfE57dBb200Ab2E30c756Ad2d4676"
detected_at: "2026-12-23T16:54:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/47=1.26 (need >=2)"
margin_diff: -0.745
margin_diff_pct: -37.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.048
max_drawdown_pct: 0.0
chg_30m_pct: 36.577
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.379
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3981 UNZIP

Coin: [[UNZIP-2b354676]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/47=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $35,847 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/47=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 54.048%, max drawdown 0.0%, 30m change 36.577%, first touch TP, hypothetical exit TP 25.379% → WIN
