---
near_miss: "NM-3205"
symbol: "DUKE"
contract: "0x6f152FC6208484DEC6Be3f3B934C2d3Ecf75DF0c"
detected_at: "2026-12-21T16:06:10-05:00"
failed_check: "F1"
failed_detail: "5m +416% (need +50..+300), 1h +481% (need <= +3500)"
margin_diff: 116.0
margin_diff_pct: 38.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 346.786
max_drawdown_pct: -37.697
chg_30m_pct: 345.296
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -38.931
hypothetical_outcome: "LOSS"
smart_wallet_count: 45
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-3205 DUKE

Coin: [[DUKE-6f15df0c]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +416% (need +50..+300), 1h +481% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +416% (need +50..+300), 1h +481% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.25 (need >=0.82)
- [[Rule F3]] PASS: liq $30,959 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 97/48=2.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 346.786%, max drawdown -37.697%, 30m change 345.296%, first touch SL, hypothetical exit STOP -38.931% → LOSS
