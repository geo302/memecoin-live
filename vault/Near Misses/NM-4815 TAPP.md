---
near_miss: "NM-4815"
symbol: "TAPP"
contract: "0x06CE3aAd52FDB50E07D3b8432e7b6491860e605e"
detected_at: "2026-12-25T18:53:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/61=1.36 (need >=2)"
margin_diff: -0.639
margin_diff_pct: -31.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.191
max_drawdown_pct: -5.044
chg_30m_pct: 13.191
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.95
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4815 TAPP

Coin: [[TAPP-06ce605e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/61=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +245% (need +50..+300), 1h +245% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $44,402 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/61=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 13.191%, max drawdown -5.044%, 30m change 13.191%, first touch neither, hypothetical exit TIME_30M 10.95% → WIN
