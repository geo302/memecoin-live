---
near_miss: "NM-2834"
symbol: "SVAG"
contract: "0xB200000000000000000000DcE4026A5a80517f0f"
detected_at: "2026-12-20T15:07:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/47=1.87 (need >=2)"
margin_diff: -0.128
margin_diff_pct: -6.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.464
max_drawdown_pct: 0.0
chg_30m_pct: 13.464
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.217
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2834 SVAG

Coin: [[SVAG-b2007f0f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/47=1.87 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +77.6% (need +50..+300), 1h +314% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $47,860 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/47=1.87 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 13.464%, max drawdown 0.0%, 30m change 13.464%, first touch neither, hypothetical exit TIME_30M 11.217% → WIN
