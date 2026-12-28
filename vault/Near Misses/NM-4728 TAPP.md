---
near_miss: "NM-4728"
symbol: "TAPP"
contract: "0x0a6373698e9150479f8a984479d7fAE7f856282B"
detected_at: "2026-12-25T13:30:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/63=1.32 (need >=2)"
margin_diff: -0.683
margin_diff_pct: -34.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.247
max_drawdown_pct: 0.0
chg_30m_pct: 8.247
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.104
hypothetical_outcome: "WIN"
smart_wallet_count: 37
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4728 TAPP

Coin: [[TAPP-0a63282b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/63=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +228% (need +50..+300), 1h +228% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $42,881 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/63=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 8.247%, max drawdown 0.0%, 30m change 8.247%, first touch neither, hypothetical exit F6_TIME 6.104% → WIN
