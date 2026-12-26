---
near_miss: "NM-3210"
symbol: "SOLC"
contract: "0x6185C628159910f25257A533A7abF49c43F95177"
detected_at: "2026-12-21T16:16:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/62=1.24 (need >=2)"
margin_diff: -0.758
margin_diff_pct: -37.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.261
max_drawdown_pct: 0.0
chg_30m_pct: 13.261
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.018
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3210 SOLC

Coin: [[SOLC-61855177]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/62=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $39,502 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/62=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 13.261%, max drawdown 0.0%, 30m change 13.261%, first touch neither, hypothetical exit TIME_30M 11.018% → WIN
