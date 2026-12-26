---
near_miss: "NM-0812"
symbol: "SMALLFRY"
contract: "0xBc7C0Aa3c0a38BBF9a8a6d1A96a6C3902c27B6E0"
detected_at: "2026-12-15T12:24:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/75=1.11 (need >=2)"
margin_diff: -0.893
margin_diff_pct: -44.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.007
max_drawdown_pct: 0.0
chg_30m_pct: 17.007
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.69
hypothetical_outcome: "WIN"
smart_wallet_count: 17
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0812 SMALLFRY

Coin: [[SMALLFRY-bc7cb6e0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/75=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +135% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $31,950 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/75=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 17.007%, max drawdown 0.0%, 30m change 17.007%, first touch neither, hypothetical exit TIME_30M 14.69% → WIN
