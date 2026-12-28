---
near_miss: "NM-5223"
symbol: "BEEBRAIN"
contract: "0xD0b4DBFA6DD5BBf8647B61BD45aA35CCd2774984"
detected_at: "2026-12-26T16:21:54-05:00"
failed_check: "F3"
failed_detail: "liq $17,248 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -2752
margin_diff_pct: -13.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.584
max_drawdown_pct: 0.0
chg_30m_pct: 10.584
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.395
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5223 BEEBRAIN

Coin: [[BEEBRAIN-d0b44984]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $17,248 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] FAIL: liq $17,248 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 46/17=2.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 10.584%, max drawdown 0.0%, 30m change 10.584%, first touch neither, hypothetical exit F6_TIME 8.395% → WIN
