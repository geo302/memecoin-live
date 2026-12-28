---
near_miss: "NM-2314"
symbol: "Nova"
contract: "0xCc920E0051f6d7a314A6FFfCd1B5FE4305c6E44E"
detected_at: "2026-12-19T12:29:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/58=1.09 (need >=2)"
margin_diff: -0.914
margin_diff_pct: -45.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 58.539
max_drawdown_pct: 0.0
chg_30m_pct: 58.539
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.743
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2314 Nova

Coin: [[Nova-cc92e44e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/58=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +118% (need +50..+300), 1h +118% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $34,149 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/58=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 58.539%, max drawdown 0.0%, 30m change 58.539%, first touch TP, hypothetical exit TP 32.743% → WIN
