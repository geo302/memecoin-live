---
near_miss: "NM-3353"
symbol: "Pilly"
contract: "0x70C8227B2b3dcbA7580732e635ca163883D936FE"
detected_at: "2026-12-22T01:37:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/57=1.37 (need >=2)"
margin_diff: -0.632
margin_diff_pct: -31.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.525
max_drawdown_pct: 0.0
chg_30m_pct: 15.525
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.238
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3353 Pilly

Coin: [[Pilly-70c836fe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/57=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +249% (need +50..+300), 1h +249% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $40,996 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/57=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 15.525%, max drawdown 0.0%, 30m change 15.525%, first touch neither, hypothetical exit TIME_30M 13.238% → WIN
