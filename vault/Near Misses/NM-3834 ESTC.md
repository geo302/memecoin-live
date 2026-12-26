---
near_miss: "NM-3834"
symbol: "ESTC"
contract: "0x5167A0570647bddb4e6731dF97Cd87Ad0841D213"
detected_at: "2026-12-23T07:25:07-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.24 (need >=0.82)"
margin_diff: -0.582
margin_diff_pct: -70.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.1
max_drawdown_pct: -0.088
chg_30m_pct: 14.1
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.464
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3834 ESTC

Coin: [[ESTC-5167d213]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.24 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +55.13% (need +50..+300), 1h +245% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.24 (need >=0.82)
- [[Rule F3]] PASS: liq $202,753 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 119/28=4.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/?%, hp n/r]

## 30-minute tracking
status done, max gain 14.1%, max drawdown -0.088%, 30m change 14.1%, first touch neither, hypothetical exit F6_TIME -0.464% → LOSS
