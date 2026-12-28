---
near_miss: "NM-4077"
symbol: "AGI"
contract: "0xB2000000000000000000000db9d243E03fEaCea5"
detected_at: "2026-12-23T22:57:15-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.75 (need >=0.82)"
margin_diff: -0.068
margin_diff_pct: -8.29
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.921
max_drawdown_pct: -15.545
chg_30m_pct: 19.823
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.217
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-4077 AGI

Coin: [[AGI-b200cea5]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.75 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +99.27% (need +50..+300), 1h +567% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.75 (need >=0.82)
- [[Rule F3]] PASS: liq $63,658 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 74/28=2.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 19.921%, max drawdown -15.545%, 30m change 19.823%, first touch SL, hypothetical exit STOP -17.217% → LOSS
