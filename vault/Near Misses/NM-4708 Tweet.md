---
near_miss: "NM-4708"
symbol: "Tweet"
contract: "0x0E3C93D2E005b305c915A4578456deB0f122FC3e"
detected_at: "2026-12-25T11:23:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/48=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 58.993
max_drawdown_pct: 0.0
chg_30m_pct: 49.396
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.583
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4708 Tweet

Coin: [[Tweet-0e3cfc3e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/48=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +152% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $37,583 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/48=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 58.993%, max drawdown 0.0%, 30m change 49.396%, first touch TP, hypothetical exit TP 30.583% → WIN
