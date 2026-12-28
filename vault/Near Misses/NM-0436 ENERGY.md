---
near_miss: "NM-0436"
symbol: "ENERGY"
contract: "0x122F4a10e24197744261fdA9e417F2eD92419e8e"
detected_at: "2026-12-11T19:26:49-05:00"
failed_check: "F1"
failed_detail: "5m +106% (need +50..+300), 1h +5246% (need <= +3500)"
margin_diff: 0
margin_diff_pct: 0.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 238.239
max_drawdown_pct: -98.203
chg_30m_pct: -98.203
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.763
hypothetical_outcome: "LOSS"
smart_wallet_count: 1
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0436 ENERGY

Coin: [[ENERGY-122f9e8e]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +106% (need +50..+300), 1h +5246% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +106% (need +50..+300), 1h +5246% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 5.32 (need >=0.82)
- [[Rule F3]] PASS: liq $20,231 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 198/84=2.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 238.239%, max drawdown -98.203%, 30m change -98.203%, first touch SL, hypothetical exit STOP -17.763% → LOSS
